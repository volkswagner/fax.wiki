Fax is a stand-alone app and only requires the Frappe environment. To install the app, run the following commands in the bench:

1. ```bench get-app https://github.com/volkswagner/fax```  
2. ```bench \--site \<sitename\> install-app fax```  
3. ```bench \--site \<sitename\> migrate```  
4. ```bench \--site \<sitename\> build```  
5. ```bench restart```