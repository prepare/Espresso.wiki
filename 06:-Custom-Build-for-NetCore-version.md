 !!- developing .... --!!


Problem:




      I can pack native lib into nuget package.
      But when nuget install the package, native library (.dll) is not copied into target built folder

Solved: 

      I build a custom build script!, I've got this idea from Kestrel project. :)
 

Steps:

1. create custom build script called 'custom_build.targets'.
    



2. 
    



see
 
1. https://chrisa.wordpress.com/2014/07/18/customising-your-build-process/

2. https://msdn.microsoft.com/en-us/library/x8zx72cd.aspx