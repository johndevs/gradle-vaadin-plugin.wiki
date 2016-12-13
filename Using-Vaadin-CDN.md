Vaadin Cloud compilation allows you to speed up your build time by using pre-compiled widgetsets hosted on the Cloud CDN.

To use this feature there are a few requirements you need to be aware of before using it:

1. Remove any ``vaadinCompile.widgetset=...`` definition you have. The CDN will name the widgetset for you.
2. Your widgetset can only contain addons provided by the Vaadin directory or Maven central. 
3. You cannot have custom client side widgets inside your application. The CDN needs to have access to all client side logic when building the widgetset.

Once you have ensured that the above requirements are met, then the only thing you need to do is to add the following to your build.gradle:
```
vaadinCompile.widgetsetCDN = true
```

That is it!