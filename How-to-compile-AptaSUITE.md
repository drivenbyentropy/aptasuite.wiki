AptaSUITE is written in Java and uses maven to compile and build executable jar files. In order to compile the latest version of AptaSUITE, please make sure than maven and git are installed on your system. Then, issue the following commands in the command line:

```shell
git clone https://github.com/drivenbyentropy/aptasuite.git
cd aptasuite
mvn package
```
This will create a `jar` file called `AptaSuite-jar-with-dependencies.jar` in the `target` folder. You can now use AptaSUITE as follows 

```shell
java -jar /path/to/aptasuite.jar [options]
```