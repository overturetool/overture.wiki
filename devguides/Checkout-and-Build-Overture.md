## Checking Out
Clone the main Overture repository ([overture](https://github.com/overturetool/overture)):

~~~
git clone https://github.com/overturetool/overture.git <target directory>
~~~

The development branch should already be checked out after you clone. In case it isn't, you can switch to it with:
~~~
git checkout development
~~~

## Building the Tool
The build system used is Maven and requires version 3.x. 

To build the core binaries, type the following command from the project root:
~~~
mvn install
~~~

To build the IDE binaries, type:
~~~
mvn install -PWith-IDE
~~~
or 
~~~
cd ide
mvn install
~~~
After the build process runs, you can find the executables in `ide/product/target/products/`.

By default, Maven will only build the binaries for whatever platform you are currently on (Windows, Linux or MacOS). If you want to build the binaries for all three platforms, use the following command:
~~~
mvn install -PWith-IDE -Pall-platforms
~~~

<!--
Checkout the main overture repository using the prefered Import from 

http://wiki.overturetool.org/index.php/Building_Overture_Headless -->