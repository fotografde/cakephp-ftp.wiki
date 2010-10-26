# CakeFTP: A FTP/SFTP Plugin for CakePHP

## Requirements

PHP5+, CakePHP 1.3+, [phpseclib](http://phpseclib.sourceforge.net/) (for SFTP)

*phpseclib is a pure-PHP secure communications library that you simply throw into your vendors folder; more info on the how to setup page.*

## Quickly!

Built into this plugin is a web based FTP client but it is disabled by default for security. Here is how to try it out:

1. Extract this package into the *app/plugins/ftp/* folder.
2. In your *app/config/bootstrap.php* file add the following line: `Configure::write('Cakeftp.enabled', true);`
3. Point your browser to http://yourwebsite.com/ftp/client

## Manual

* [[How To Setup]]
* [[Usage]]

## License

CakeFTP is offered under an [MIT license](http://www.opensource.org/licenses/mit-license.php).

## Copyright

2010 Kyle Robinson Young, [kyletyoung.com](http://kyletyoung.com)

If you found this release useful please let the author know! Follow on [Twitter](http://twitter.com/kyletyoung)

