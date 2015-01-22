# CakeFTP: A FTP/SFTP Plugin for CakePHP

## Requirements

PHP 5.2.6+, CakePHP 2.0+

## Quickly!

Built into this plugin is a web based FTP client but it is disabled by default for security. Here is how to try it out:

1. Extract this package into the *app/Plugin/Ftp/* folder. It is best to use composer:
   `composer require fotografde/cakephp-ftp:dev-master`

1. Enable the plugin in your *app/Config/bootstrap.php* file: `CakePlugin::load('Ftp');`.
1. Also in your *app/Config/bootstrap.php* file add the following line: `Configure::write('Cakeftp.enabled', true);` to enable the web based FTP client.
1. Point your browser to http://yourwebsite.com/ftp/client

## Manual

* [[How To Setup]]
* [[Usage]]

## License

CakeFTP is offered under an [MIT license](http://www.opensource.org/licenses/mit-license.php).

## Copyright

2011 Kyle Robinson Young, [dontkry.com](http://dontkry.com)

If you found this release useful please let the author know! Follow on [Twitter](http://twitter.com/kyletyoung)
