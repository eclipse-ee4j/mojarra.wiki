- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  Eclipse Foundation
- [x] Product Name, Version and download URL (if applicable):<br/>
  *   [Mojarra 4.1.0](https://github.com/eclipse-ee4j/mojarra/releases/tag/4.1.0-RELEASE)
  * [Eclipse Glassfish 8.0.0-M6](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-M6/glassfish-8.0.0-M6.zip) (JDK 21)
   * [Eclipse Glassfish 8.0.0-JDK-17-M6](https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/8.0.0-JDK17-M6/) (JDK 17)
- [x] Specification Name, Version and download URL:<br/>
  [Jakarta Faces, 4.1](https://jakarta.ee/specifications/faces/4.1/)
- [x] TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  [Jakarta Faces TCK 4.1](https://download.eclipse.org/faces/jakartaee11/staged/eftl/jakarta-faces-tck-4.1.0.zip), SHA-256: `9c9c587bf8bd66bee380650002e5522b0e318abb8ec8211b1f99ce2c8b38fc5c`
- [x] Public URL of TCK Results Summary:<br/>
  https://github.com/eclipse-ee4j/mojarra/wiki/Jakarta-Faces-4.1-TCK-Mojarra-Results
- [x] Any Additional Specification Certification Requirements:<br/>
  None
- [x] Java runtime used to run the implementation:<br/>
  * openjdk version "21.0.2" 2024-01-16 LTS OpenJDK Runtime Environment Temurin-21.0.2+13 (build 21.0.2+13-LTS) OpenJDK 64-Bit Server VM Temurin-21.0.2+13 (build 21.0.2+13-LTS, mixed mode)
  * openjdk version "17.0.2" 2022-01-18 OpenJDK Runtime Environment (build 17.0.2+8-86) OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
  Darwin 23.3.0 (macOS)
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

## Results

### JDK 21

```
SHA TCK = 9c9c587bf8bd66bee380650002e5522b0e318abb8ec8211b1f99ce2c8b38fc5c

SHA MOJARRA = 4c4b92d3e66c835339c5f5bb9ca826fa0dba86e03b8ca4aa5cb1f34d4f9472f5

JAVA VERSION = openjdk version "21.0.2" 2024-01-16 LTS
OpenJDK Runtime Environment Temurin-21.0.2+13 (build 21.0.2+13-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.2+13 (build 21.0.2+13-LTS, mixed mode)

OS = Darwin 23.3.0 Darwin Kernel Version 23.3.0: Wed Dec 20 21:30:44 PST 2023; root:xnu-10002.81.5~7/RELEASE_ARM64_T6000 arm64

COMMAND = mvn clean && mvn clean install -Dglassfish.version=8.0.0-M6 -Dfaces.version=4.1.0 -Dmojarra.noupdate=true


[INFO] Reactor Summary for Jakarta Faces 4.1.0 TCK 4.1.0:
[INFO] 
[INFO] Jakarta Faces 4.1.0 TCK ............................ SUCCESS [  9.184 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Util .............. SUCCESS [  2.080 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 ......... SUCCESS [  1.091 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Ajax .. SUCCESS [02:50 min]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Bean Validator SUCCESS [  9.122 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Init/Destroy Events SUCCESS [  9.736 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Method Validation SUCCESS [  8.806 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Multi-Tenant Sets TCCL SUCCESS [  1.241 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI without a beans.xml SUCCESS [ 10.417 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - childCountTest SUCCESS [ 12.107 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - compositeComponent SUCCESS [  8.785 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Expression Language Lambda SUCCESS [ 10.333 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Facelets Template SUCCESS [ 12.135 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Multi Field Validation SUCCESS [  8.892 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Protected View SUCCESS [  9.880 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - ViewScope SUCCESS [ 13.400 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - ViewAction CDI ViewScoped SUCCESS [  8.815 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - View Expired SUCCESS [  1.305 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - viewParameter with null value for Ajax SUCCESS [ 10.024 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 ......... SUCCESS [  0.919 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Ajax .. SUCCESS [ 17.886 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - CDI ... SUCCESS [ 22.966 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - commandScript SUCCESS [ 15.588 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Converter SUCCESS [  9.900 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - disableFaceletToXhtmlMapping SUCCESS [  8.902 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - EL .... SUCCESS [ 13.439 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Exact mapping SUCCESS [ 11.009 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - FaceletCacheFactory SUCCESS [  8.865 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Facelets SUCCESS [ 13.246 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - facesConverter SUCCESS [  8.846 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - facesDataModel SUCCESS [  8.804 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Flash . SUCCESS [  8.809 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - getViews SUCCESS [ 13.480 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - importConstants SUCCESS [ 13.676 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - localizedComposite SUCCESS [ 10.852 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - namespacedView SUCCESS [ 11.849 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - passthrough SUCCESS [  8.881 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - searchExpression SUCCESS [ 13.732 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - System Event SUCCESS [  8.806 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - uidecorate SUCCESS [  8.732 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - UIInput SUCCESS [ 14.237 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - UIInput Required True Always Validate SUCCESS [  8.823 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - validateWholeBean SUCCESS [  8.805 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - websocket SUCCESS [  9.777 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - xhtmlMappingToFaceletByDefault SUCCESS [ 12.075 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - xhtmlNamespaces SUCCESS [  1.983 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 ......... SUCCESS [  0.936 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - f:ajax  SUCCESS [ 22.053 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - beanValidation SUCCESS [ 14.131 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - CDI ... SUCCESS [ 56.077 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - doctype SUCCESS [ 14.047 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - Extensionless Mapping SUCCESS [ 13.927 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - h:inputFile SUCCESS [ 35.820 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - h:inputText SUCCESS [ 13.460 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - Java Page SUCCESS [ 13.787 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - Java Page with Metadata SUCCESS [ 13.871 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - namespaces SUCCESS [ 14.034 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - resources SUCCESS [ 14.354 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - f:selectItemGroup SUCCESS [ 14.020 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - f:selectItemGroups SUCCESS [ 14.024 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - h:selectManyCheckbox SUCCESS [ 14.041 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 ......... SUCCESS [  0.893 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - facesMessage SUCCESS [  1.969 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - headAndBodyRenderer SUCCESS [ 20.096 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - uiRepeat SUCCESS [ 15.333 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - uuidConverter SUCCESS [ 15.675 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Old TCK Selenium .. SUCCESS [  0.879 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Old TCK Port - Ajax SUCCESS [ 23.591 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Old TCK Port - commandLink SUCCESS [ 15.505 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - protectedViews SUCCESS [ 31.439 s]
[INFO] Old Jakarta Faces TCK - build ...................... SUCCESS [02:09 min]
[INFO] Old Jakarta Faces TCK - main ....................... SUCCESS [  0.627 s]
[INFO] Old Jakarta Faces TCK - run ........................ SUCCESS [  02:29 h]
[INFO] Faces TCK Signature Test ........................... SUCCESS [ 10.306 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  02:48 h
[INFO] Finished at: 2024-05-18T14:48:58+02:00
[INFO] ------------------------------------------------------------------------
```

### JDK 17

```
SHA TCK = 9c9c587bf8bd66bee380650002e5522b0e318abb8ec8211b1f99ce2c8b38fc5c

SHA MOJARRA = 4c4b92d3e66c835339c5f5bb9ca826fa0dba86e03b8ca4aa5cb1f34d4f9472f5

JAVA VERSION = openjdk version "17.0.2" 2022-01-18
OpenJDK Runtime Environment (build 17.0.2+8-86)
OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)

OS = Darwin 23.3.0 Darwin Kernel Version 23.3.0: Wed Dec 20 21:30:44 PST 2023; root:xnu-10002.81.5~7/RELEASE_ARM64_T6000 arm64

COMMAND = mvn clean && mvn clean install -Dglassfish.version=8.0.0-JDK17-M6 -Dfaces.version=4.1.0 -Dmojarra.noupdate=true

[INFO] Reactor Summary for Jakarta Faces 4.1.0 TCK 4.1.0:
[INFO] 
[INFO] Jakarta Faces 4.1.0 TCK ............................ SUCCESS [  9.183 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Util .............. SUCCESS [  2.286 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 ......... SUCCESS [  1.381 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Ajax .. SUCCESS [02:53 min]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Bean Validator SUCCESS [  9.620 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Init/Destroy Events SUCCESS [  9.479 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Method Validation SUCCESS [ 12.475 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI Multi-Tenant Sets TCCL SUCCESS [  1.631 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - CDI without a beans.xml SUCCESS [ 13.998 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - childCountTest SUCCESS [ 12.997 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - compositeComponent SUCCESS [ 13.716 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Expression Language Lambda SUCCESS [ 12.514 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Facelets Template SUCCESS [ 12.876 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Multi Field Validation SUCCESS [ 15.523 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - Protected View SUCCESS [  8.828 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - ViewScope SUCCESS [ 13.416 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - ViewAction CDI ViewScoped SUCCESS [ 13.490 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - View Expired SUCCESS [  1.572 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - viewParameter with null value for Ajax SUCCESS [  9.865 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 ......... SUCCESS [  1.376 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Ajax .. SUCCESS [ 18.158 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - CDI ... SUCCESS [ 22.641 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - commandScript SUCCESS [ 14.538 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Converter SUCCESS [  9.975 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - disableFaceletToXhtmlMapping SUCCESS [  8.853 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - EL .... SUCCESS [ 12.447 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Exact mapping SUCCESS [  9.980 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - FaceletCacheFactory SUCCESS [  8.857 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Facelets SUCCESS [ 12.585 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - facesConverter SUCCESS [  8.879 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - facesDataModel SUCCESS [  8.771 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - Flash . SUCCESS [ 12.832 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - getViews SUCCESS [ 10.047 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - importConstants SUCCESS [  8.762 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - localizedComposite SUCCESS [ 13.142 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - namespacedView SUCCESS [ 11.134 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - passthrough SUCCESS [  8.794 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - searchExpression SUCCESS [ 12.662 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - System Event SUCCESS [  8.813 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - uidecorate SUCCESS [ 13.119 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - UIInput SUCCESS [ 13.299 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - UIInput Required True Always Validate SUCCESS [ 13.801 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - validateWholeBean SUCCESS [ 12.341 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - websocket SUCCESS [  9.158 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - xhtmlMappingToFaceletByDefault SUCCESS [ 11.203 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.3 - xhtmlNamespaces SUCCESS [  2.344 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 ......... SUCCESS [  1.400 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - f:ajax  SUCCESS [ 23.186 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - beanValidation SUCCESS [ 14.175 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - CDI ... SUCCESS [ 53.417 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - doctype SUCCESS [ 13.693 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - Extensionless Mapping SUCCESS [ 13.872 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - h:inputFile SUCCESS [ 35.518 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - h:inputText SUCCESS [ 14.058 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - Java Page SUCCESS [ 13.540 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - Java Page with Metadata SUCCESS [ 14.103 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - namespaces SUCCESS [ 14.548 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - resources SUCCESS [ 14.039 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - f:selectItemGroup SUCCESS [ 14.020 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - f:selectItemGroups SUCCESS [ 14.257 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.0 - h:selectManyCheckbox SUCCESS [ 14.011 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 ......... SUCCESS [  1.294 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - facesMessage SUCCESS [  2.690 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - headAndBodyRenderer SUCCESS [ 15.173 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - uiRepeat SUCCESS [ 15.491 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 4.1 - uuidConverter SUCCESS [ 15.868 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Old TCK Selenium .. SUCCESS [  1.303 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Old TCK Port - Ajax SUCCESS [ 23.307 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Old TCK Port - commandLink SUCCESS [ 15.641 s]
[INFO] Jakarta Faces TCK 4.1.0 - Test - Faces 2.2 - protectedViews SUCCESS [ 31.733 s]
[INFO] Old Jakarta Faces TCK - build ...................... SUCCESS [01:51 min]
[INFO] Old Jakarta Faces TCK - main ....................... SUCCESS [  0.855 s]
[INFO] Old Jakarta Faces TCK - run ........................ SUCCESS [  02:25 h]
[INFO] Faces TCK Signature Test ........................... SUCCESS [  8.558 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  02:44 h
[INFO] Finished at: 2024-05-17T12:00:01+02:00
```