参考: [spring mvc controller跳转及传值](https://www.jianshu.com/p/d6acffcf61ad)

> #### 1. ModelMap中put()方法和addAttribute()方法区别：

`public ModelMap addAttribute(String attributeName, Object attributeValue){

   Assert.notNull(attributeName, "Model attribute name must not be null"); 

   put(attributeName, attributeValue);  

   return this;  

}`