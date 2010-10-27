# How To Setup

## Plugin Setup

Extract the contents of the cakeftp package into *app/plugins/ftp/* or use [git clone](http://www.kernel.org/pub/software/scm/git/docs/git-clone.html) or [git submodule](http://www.kernel.org/pub/software/scm/git/docs/git-submodule.html) in your plugins folder:

	cd app/plugins
	git clone git://github.com/shama/cakeftp.git ftp

## Connection Setup

### Method One

The simplest way to setup a connection is to create a config named 'cakeftp'. Add the following to your *app/config/database.php* file:

	var $cakeftp = array(
		'datasource' => 'ftp.ftp',
		'host' => 'example.com',
		'username' => 'testuser',
		'password' => '1234',
		'type' => 'ftp',
	);

### Method Two

You can setup multiple connections and decide which one you want to use later as well. For example in your *app/config/database.php* file:

	var $example_com = array(
		'datasource' => 'ftp.ftp',
		'host' => 'example.com',
		'username' => 'testuser',
		'password' => '1234',
		'type' => 'ftp',
	);
	var $test_com = array(
		'datasource' => 'ftp.ftp',
		'host' => 'test.com',
		'username' => 'testuser',
		'password' => '1234',
		'type' => 'ssh',
	);

Then later to connect with the test_com connection do (Ftp being the name of the model):

`$this->Ftp->useDbConfig = 'test_com';`

### Method Three

You can also dynamically connect at any time. First just make sure you don't have a config named 'cakeftp' in your *app/config/database.php* file. Then use the following code to connect (Ftp being the name of the model):

	$connected = $this->Ftp->connect(array(
		'host' => 'example.com',
		'username' => 'user',
		'password' => '1234',
		'type' => 'ssh',
	));

## SFTP/SSH Setup

This plugin uses [phpseclib](http://phpseclib.sourceforge.net/), a pure-PHP secure communications library written by TerraFrost (Jim Wigginton). Simply download the library and extract it into a folder named *phpseclib* in your *vendors* folder.

## Other Config Options

	var $cakeftp = array(
		'datasource' => 'ftp.ftp',
		'host' => 'example.com',
		'username' => 'testuser',
		'password' => '1234',
		'type' => 'ftp',
		
		// FTP SPECIFIC
		'passive' => true,	// PASSIVE MODE
		'timeout' => 5,		// IN SECONDS

		/**
		 * CACHING
		 * Set the name of a cache config or 
		 * set to true to use the default cakeftp one
		 */
		'cache' => false,
	);


## Examples

Check the *controllers/client_controller.php* in the package for examples.

