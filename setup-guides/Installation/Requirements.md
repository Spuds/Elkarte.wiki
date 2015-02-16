[**INSTALLATION**](Installation-Home) > [**REQUIREMENTS**](Requirements)

## Server requirements:
PHP 5.2+, MySQL 5.0.19 or Postgresql 8.3

* A webserver or web hosting account running on any major Operating System with support for PHP
  * Apache, Nginx, Lighttpd or IIS webserver
* A SQL database system, one of:
  * MySQL Improved (**MySQLi**) 5.0.19 or above
  * PostgreSQL 8.3 or above
* PHP 5.2.11+ (5.3.0 recommended)
  * max_input_time set to a value of at least 30.
  * post_max_size and upload_max_filesize set to the size of the largest attachments you wish to be able to upload.
  * memory_limit set to at least 16M.
  * max_execution_time set to at least 15.
  * register_globals set to Off.
  * safe mode disabled
  * BCMath library enabled for using the OpenID registration method.
  * GD Graphics Library or Imagemagick

## Client requirements:
Current stable versions of Opera, Chrome, Safari, Firefox.  Supports Internet Explorer 8 with some visual fallback.  Supports Mobile browsers with built in responsive theme.
