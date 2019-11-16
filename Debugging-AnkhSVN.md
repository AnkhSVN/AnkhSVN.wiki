set Ankh.Package as the startup project. Then go into properties of that project and set options under Debug:

* Start external program
  ```
  <Visual studio installation path>\Common7\IDE\devenv.exe
  ```
* Command line arguments
  ```
  /RootSuffix Exp
  ```