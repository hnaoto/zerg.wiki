##How to create "global variable" in Django templates


In the scenario where multiple templates use the same variable, it is tedious to pass the same variable again and again from different functions in views.py 







The basic mechanics of creating "global variable" in templates is to writing customized context processor. 



##How to create your own context-processor 


I. create a context_processors.py under /yourapp directory(settings.py)







PS: You could put context_processors.py in other directory but it would be easy to configure the path later if you put context_processors.py in the same folder as settings.py 's.


