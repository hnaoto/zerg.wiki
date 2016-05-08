##How to create "global variable" in Django templates


* In the scenario where multiple templates use the same variable, it is tedious to pass the same variable again and again from different functions in views.py 









* The basic mechanics of creating "global variable" in templates is to writing customized context processor. 



##How to create your own context-processor 


* create a context_processors.py under /yourapp directory




You could put context_processors.py in other directories but it would be easy to keep everything organized if you put context_processors.py in the same folder as veiws.py 's.





* Import 

```
from .models import Foo

def foo(request):
  # you might need this line for unit tests
  if request.user.is_authenticated and request.user.is_active: 
    count = len(Foo.objects.filter(user = request.user))
    return {"foo_count" :count} 
```
  
The example above is returning the number of object Foo connected with certain user. 



