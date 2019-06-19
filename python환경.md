python환경

* Miniconda3
* 파이참을 설치

Anaconda Prompt 에서 
C:\ProgramData\venv36_3


[conda config]   
conda config --set ssl_verify false   
conda update -n base -c defaults conda   

conda create -n venv36 python=3.6

conda create -n C:\ProgramData\venv36_3 python=3.6

# To activate this environment, use
#
#     $ conda activate venv36_3
#
# To deactivate an active environment, use
#
#     $ conda deactivate

conda activate venv36   

설치를 하려 하는데 conda 명령어를 못찾는다.   
dos 커멘드를 닫고 새로 연다   

conda install -c conda-forge jupyter==1.0.0     
conda install -c conda-forge jupyterlab==0.32.1     


-----   
pip install numpy==1.14.3   
pip install pandas==0.23.0   
pip install xlrd==1.1.0  

conda install -c conda-forge  numpy==1.14.3   
conda install -c conda-forge  pandas==0.23.0   
conda install -c conda-forge  xlrd==1.1.0    

----
conda install -c conda-forge  matplotlib==2.2.2    


conda activate C:\ProgramData\venv36_3    
C:\ProgramData\venv36_3\Scripts\jupyter-notebook.exe   

http://localhost:8888/lab   




jupyter notebook --generate-config    
Writing default config to: C:\home\pd255922\.jupyter\jupyter_notebook_config.py   
Replace by c.NotebookApp.notebook_dir = 'C:\home2\'   
C:\home\pd255922\.jupyter\jupyter_notebook_config.py    
 
패키지 목록 버전 드리고