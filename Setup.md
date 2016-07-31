## Requirements
To setup your first Basej server, make sure you have **Python 2.x** on your computer. If you want open your server on internet, please open the default port which is **8044**.

## Installation
Download the [source](https://github.com/Goldware/Basej.git) of Basej, decompress it and configure the listener adress, the listener port (default : 8044), then the login informations, namely the username and the password.

Next, you must create a base and a cluster. First, go to _/base_. There's already a base called "test". If you would create another base, create a folder and named it with the name of your base. Then, open _/base/list.json_ and in the array, put the name of your base.

To finish, you will create a cluster to put your data. First, go to the path of your base and create a folder named with the name of your cluster. In this folder, create two files _values.json_ and _pattern.json_. In _pattern.json_ writes an array likes this : 
`['', '', 0]`
The file _pattern.json_ will set the rules of your cluster. Here, we decided this cluster accept 3 values, whose 2 _string_ and one _integer_.

Now, you will be able to setup your client with your server, and you will put data in your clusters.

## Client
Who said server, said client. For the time being, PHP is the only language who has a connector with Basej. This connector or client, is located in the source rootpath _Client/php_.
In this folder, there is _index.php_ and _basej.php_ (the connector). To learn how to use it, visit this [link](https://github.com/Goldware/Basej/wiki/PHP-Client).

## Launch server
To launch your Basej server, it's so easy. If you're on Linux, execute the script _launch-linux.sh_, and on Windows, execute _launch-windows.bat_. Now you're ready to publish your applications !
