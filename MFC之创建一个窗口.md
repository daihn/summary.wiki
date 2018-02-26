MFC简介：
微软基础类库（英语：Microsoft Foundation Classes，简称MFC）是微软公司提供的一个类库（class libraries），以C++类的形式封装了Windows API，并且包含一个应用程序框架，以减少应用程序开发人员的工作量。其中包含大量Windows句柄封装类和很多Windows的内建控件和组件的封装类。

IDE：vs2010
<br> 
过程：
- 1.新建一个win32的空项目
- 2.创建头文件mfc.h mfc.cpp
- 3.mfc.h 引入头文件<afxwin.h>(afxwin.h是MFC编程的必需文件，其中包含如CString，CEdit类运行所必需的头文件，最好保证该句在头文件首行；它还会调用windows.h，该头文件包含有数据类型的定义、API入口点定义和其它有用的参数信息 )
</br>

