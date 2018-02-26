MFC简介：
微软基础类库（英语：Microsoft Foundation Classes，简称MFC）是微软公司提供的一个类库（class libraries），以C++类的形式封装了Windows API，并且包含一个应用程序框架，以减少应用程序开发人员的工作量。其中包含大量Windows句柄封装类和很多Windows的内建控件和组件的封装类。

IDE：vs2010
<br> 
过程：
- 1.新建一个win32的空项目
- 2.创建头文件mfc.h mfc.cpp
- 3.mfc.h 引入头文件<afxwin.h>(afxwin.h是MFC编程的必需文件，会调用windows.h，API入口点定义和其它有用的参数信息 )
- 4.继承CWndApp,CWndFrame,不并声明一个全局变量app
- 5.入口函数InitInstance()
- 6.创建窗口对象，和更新显示
- 7.
</br>

