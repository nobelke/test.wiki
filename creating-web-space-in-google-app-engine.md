[google cloud setting up python environment](https://cloud.google.com/python/setup#installing_and_using_virtualenv)  

1) install python interpreters for python 3 and 2



    [python 2.7.15 msi installer](https://www.python.org/downloads/release/python-2715/)  



    [python 3.7.1 exe installer](https://www.python.org/ftp/python/3.7.1/python-3.7.1-webinstall.exe)  

adapt path variable start -> configure -> system & security -> system -> advanced system settings -> environment variables  
add: c:\python27\scripts 
  
2) install virtual environment:  
      pip install --upgrade virtualenv  

run python3 environment  

virtualenv --python "C:\Users\peter\AppData\Local\Programs\Python\Python37-32\python.exe" env  
.\env\Scripts\activate  
stop env: deactivate  

install editor "atom" to interact with github
[atom](https://atom.io/)

install [google cloud SDK](https://cloud.google.com/sdk/)  
  
pip install --upgrade google-cloud-storage  

install [google cloud client]()


