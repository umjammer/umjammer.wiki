# Maven Ant Tasks

for maven version 3
(original maven-ant-tasks doesn't support maven 3)

create .jar

```shell
$ git clone https://github.com/atlassian/maven-ant-tasks.git
$ cd maven-ant-tasks
$ mvn clean package
$ cp target/maven-ant-tasks-2.1.3-atlassian-3.jar ~/lib/java
```

build.xml

```xml
  <path id="maven-ant-tasks.classpath">
    <fileset dir="${user.home}/lib/java/">
      <include name="maven-ant-tasks*.jar" />
    </fileset>
  </path>
  <typedef resource="org/apache/maven/artifact/ant/antlib.xml" uri="urn:maven-artifact-ant"
           classpathref="maven-ant-tasks.classpath" /> 
```