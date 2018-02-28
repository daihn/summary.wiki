关于本机IP地址的获取小结：  
    因为工作需要，需要这个数据。开始以为很简单，但是。。。。。。  
    其实电脑中有很多IP地址，比如坑爹的VPN，如果你的电脑是两个网卡的话，也会。。。  
    这里的应用场景是：获取本机IP，不显示VPN的地址。  
    但是函数的获取会优先获取VPN的地址，坑、、、、  
思路：  
    获取所有IP，取容器中最后那个IP，可能有很多问题吧。。。  
    但是满足了我的目前需求，可能有哪个用户会有N个IP，本机IP在中间，，，，  
    目前没有这样的环境，无法测试。  

- 正题来了  

***

代码如下：
<pre>
/*-----------------------------------------------------------------------------
// Function Name : getNICIPAddress
// Author        : hn.dai
// Date			 : 2018/2/13
// Description	 : Get the NICIPAddress
// Parameters	 : void		
// Return        : void
//---------------------------------------------------------------------------*/
void CBoschAutoDiscovery::getNICIPAddress()
{
#pragma comment(lib,"ws2_32.lib")
	char out[15] = {0};

	int size = sizeof(out);
	WORD v = MAKEWORD(1, 1);  
	WSADATA wsaData;  
	WSAStartup(v, &wsaData);

	struct hostent *phostinfo = gethostbyname("");
	char *p = NULL;
	for(int i=0;i < 1000; i++)
	{
		p = inet_ntoa (* ((struct in_addr *)(phostinfo->h_addr_list[i])) ); 
                
                // 判断是否为最后一个ip地址
		if(phostinfo->h_addr_list[i]+phostinfo->h_length>=phostinfo->h_name)
		{
			break;
		}
	}
	strncpy(out, p, size - 1);  
	out[size - 1] = '\0';  
	WSACleanup();
	this->m_strNICIPAddress = std::string(out);
}
</pre>