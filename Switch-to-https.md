This is the opposite of the stock example from the Add-on's description.  It moves from the **http://** version of a site to its **https://** one if that exists.

"Visit 'http' site" for the name, "^https:.*" for the expression, tick the "use as menu label" item, and finally "http://$h" in the action field

* **Name**  
   To https://
* **Expression**  
   ```^https:.*```
* **Action**  
   *(for the top level of the site)*  
   ```http://$h/```  
   *(for the current page)*  
   ```http://$h/$p```

I suggest ticking *Use the action as the menu label*.