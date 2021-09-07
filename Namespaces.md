# Namespaces
Namespaces prevent class names from becoming long and avoid clashes with other classes, which could result in names such as “MyProject_Controller_FileUpload”.

By following the PHP Standards Recommendation PSR-4, the application can use Composer’s autoloading mechanism for loading files, thus decreasing complexity and adding frictionless interoperability among dependencies. 

Namespaces are defined using the keyword namespace, placed on the line immediately after the opening <?php, and can span several levels or sub-namespaces (similar to having several subdirectories where placing a file), which are separated using a \ character.

```php
namespace CoolSoft\ImageResizer\Controllers;
class ImageUpload { [...] }
```