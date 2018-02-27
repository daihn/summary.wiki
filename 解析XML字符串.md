代码如下：
<pre>
/*-----------------------------------------------------------------------------
// Function Name : decodeXML
// Author        : hn.dai
// Date			 : 2018/2/13
// Description	 : Decode the XML string
// Parameters	 : void		
// Return        : void
//---------------------------------------------------------------------------*/
string CBoschAutoDiscovery::decodeXML(char *buffer, char *labelHead)
{
	char *str1 = buffer;
	std::string labelTail = std::string(labelHead).substr(0,1) + "/" + std::string(labelHead).substr(1);
	string out;
	
	str1 = strstr(str1, labelHead);
	if(str1 != NULL)
	{
		std::string str = str1;
		int size1 = strlen(str1);
		str1 = str1 + strlen(labelHead);
		str1 = strstr(str1,labelTail.c_str());
		int size2 = strlen(str1);
		str = str.substr(strlen(labelHead),size1 - size2 - strlen(labelHead));
		out = str;
	}
	
	return out;
}

</pre>

备注：
优点：只是针对解析xml字符串的。
缺点：应用场景比较单一，和msxml（微软提供）、markup、TinyXml这三种是没得比的。
写高大上代码的时候可以使用后三者其一。


