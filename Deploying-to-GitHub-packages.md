Maven doesn't like capital letters:
```
$ mvn deploy
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] ML                                                                 [pom]
[INFO] com.ibm.wala.cast.python                                           [jar]
[INFO] com.ibm.wala.cast.python.jython                                    [jar]
[INFO] com.ibm.wala.cast.python.jython3                                   [jar]
[INFO] com.ibm.wala.cast.python.test                                      [jar]
[INFO] com.ibm.wala.cast.python.jython.test                               [jar]
[INFO] com.ibm.wala.cast.python.jython3.test                              [jar]
[INFO] com.ibm.wala.cast.python.ml                                        [jar]
[INFO] com.ibm.wala.cast.python.ml.test                                   [jar]
[INFO] 
[INFO] --------------------------< com.ibm.wala:ML >---------------------------
[INFO] Building ML 0.1.0-SNAPSHOT                                         [1/9]
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- maven-install-plugin:2.4:install (default-install) @ ML ---
[INFO] Installing /home/rk1424/git/ML/pom.xml to /home/rk1424/.m2/repository/com/ibm/wala/ML/0.1.0-SNAPSHOT/ML-0.1.0-SNAPSHOT.pom
[INFO] 
[INFO] --- maven-deploy-plugin:2.7:deploy (default-deploy) @ ML ---
Downloading from github: https://maven.pkg.github.com/ponder-lab/ML/com/ibm/wala/ML/0.1.0-SNAPSHOT/maven-metadata.xml
Uploading to github: https://maven.pkg.github.com/ponder-lab/ML/com/ibm/wala/ML/0.1.0-SNAPSHOT/ML-0.1.0-20230426.155735-1.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for ML 0.1.0-SNAPSHOT:
[INFO] 
[INFO] ML ................................................. FAILURE [  0.500 s]
[INFO] com.ibm.wala.cast.python ........................... SKIPPED
[INFO] com.ibm.wala.cast.python.jython .................... SKIPPED
[INFO] com.ibm.wala.cast.python.jython3 ................... SKIPPED
[INFO] com.ibm.wala.cast.python.test ...................... SKIPPED
[INFO] com.ibm.wala.cast.python.jython.test ............... SKIPPED
[INFO] com.ibm.wala.cast.python.jython3.test .............. SKIPPED
[INFO] com.ibm.wala.cast.python.ml ........................ SKIPPED
[INFO] com.ibm.wala.cast.python.ml.test ................... SKIPPED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.545 s
[INFO] Finished at: 2023-04-26T11:57:35-04:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-deploy-plugin:2.7:deploy (default-deploy) on project ML: Failed to deploy artifacts: Could not transfer artifact com.ibm.wala:ML:pom:0.1.0-20230426.155735-1 from/to github (https://maven.pkg.github.com/ponder-lab/ML): Transfer failed for https://maven.pkg.github.com/ponder-lab/ML/com/ibm/wala/ML/0.1.0-SNAPSHOT/ML-0.1.0-20230426.155735-1.pom 422 Unprocessable Entity -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
```
To solve the "Unprocessable Entity" problem, change `ML` to `ml` and deploy:
```diff
diff --git a/com.ibm.wala.cast.python.jython.test/pom.xml b/com.ibm.wala.cast.python.jython.test/pom.xml
index 53198ab..aca4087 100644
--- a/com.ibm.wala.cast.python.jython.test/pom.xml
+++ b/com.ibm.wala.cast.python.jython.test/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.jython.test</artifactId>
diff --git a/com.ibm.wala.cast.python.jython/pom.xml b/com.ibm.wala.cast.python.jython/pom.xml
index bdeac4b..e8941a6 100644
--- a/com.ibm.wala.cast.python.jython/pom.xml
+++ b/com.ibm.wala.cast.python.jython/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.jython</artifactId>
diff --git a/com.ibm.wala.cast.python.jython3.test/pom.xml b/com.ibm.wala.cast.python.jython3.test/pom.xml
index 66b7eb7..0c37a78 100644
--- a/com.ibm.wala.cast.python.jython3.test/pom.xml
+++ b/com.ibm.wala.cast.python.jython3.test/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.jython3.test</artifactId>
diff --git a/com.ibm.wala.cast.python.jython3/pom.xml b/com.ibm.wala.cast.python.jython3/pom.xml
index cbe8257..cb2ad88 100644
--- a/com.ibm.wala.cast.python.jython3/pom.xml
+++ b/com.ibm.wala.cast.python.jython3/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.jython3</artifactId>
diff --git a/com.ibm.wala.cast.python.ml.test/pom.xml b/com.ibm.wala.cast.python.ml.test/pom.xml
index 4988b84..09d24e2 100644
--- a/com.ibm.wala.cast.python.ml.test/pom.xml
+++ b/com.ibm.wala.cast.python.ml.test/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.ml.test</artifactId>
diff --git a/com.ibm.wala.cast.python.ml/pom.xml b/com.ibm.wala.cast.python.ml/pom.xml
index 29b1ba8..1e6edae 100644
--- a/com.ibm.wala.cast.python.ml/pom.xml
+++ b/com.ibm.wala.cast.python.ml/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.ml</artifactId>
diff --git a/com.ibm.wala.cast.python.test/pom.xml b/com.ibm.wala.cast.python.test/pom.xml
index 040035f..85895d2 100644
--- a/com.ibm.wala.cast.python.test/pom.xml
+++ b/com.ibm.wala.cast.python.test/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python.test</artifactId>
diff --git a/com.ibm.wala.cast.python/pom.xml b/com.ibm.wala.cast.python/pom.xml
index b1914c5..0f61349 100644
--- a/com.ibm.wala.cast.python/pom.xml
+++ b/com.ibm.wala.cast.python/pom.xml
@@ -2,7 +2,7 @@
   <modelVersion>4.0.0</modelVersion>
   <parent>
     <groupId>com.ibm.wala</groupId>
-    <artifactId>ML</artifactId>
+    <artifactId>ml</artifactId>
     <version>0.1.0-SNAPSHOT</version>
   </parent>
   <artifactId>com.ibm.wala.cast.python</artifactId>
diff --git a/pom.xml b/pom.xml
index c5dc676..f60032c 100644
--- a/pom.xml
+++ b/pom.xml
@@ -4,7 +4,7 @@
     xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <modelVersion>4.0.0</modelVersion>
   <groupId>com.ibm.wala</groupId>
-  <artifactId>ML</artifactId>
+  <artifactId>ml</artifactId>
   <version>0.1.0-SNAPSHOT</version>
   <packaging>pom</packaging>
   <properties>
```
