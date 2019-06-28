> https://pip.pypa.io/en/stable/user_guide/#configuration

> You may want to add the trusted hosts and proxy to your config file. 

> %APPDATA%\pip\pip.ini
> C:\Users\Administrator\AppData\Roaming\pip\

> pip.ini (Windows) or pip.conf (unix)


[global]
trusted-host = pypi.python.org
               pypi.org
               files.pythonhosted.org

pip install --upgrade pip


* JPype1   
pip install JPype1-0.6.3.tar.gz
pip install konlpy-0.5.1.tar.gz
pip install customized_konlpy_0.0.64.zip

* 1111
%windir%\System32\cmd.exe "/K" C:\Programs\Miniconda3\Scripts\activate.bat C:\Programs\Miniconda3

* 2222222222
conda config --set ssl_verify false
conda install -c conda-forge JPype1==0.6.3

JPype1 한단계 다운그레이드 하니 설치 되었다.ㅜ    
JPype1‑0.6.3‑cp37‑cp37m‑win_amd64.whl  >>>
JPype1‑0.6.3‑cp36‑cp36m‑win_amd64.whl  

* customized-konlpy   
https://github.com/lovit/customized_konlpy


 >>> import jpype
 >>> p = jpype.getDefaultJVMPath()
 >>> jpype.startJVM( p )

https://github.com/konlpy/konlpy/issues/24

* JAVA_HOME 반드시 설정, PATH
JAVA_HOME = D:\java\jre_1_8\bin\
PATH=%JAVA_HOME%\bin;

