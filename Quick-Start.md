Here's a quick few steps that may help you get started:

1) Download the SDK to your project (however way you wish) 

2) You will need to either make your own config file or edit the one in the SDK (not advisable -- may be overwritten when you update). The default config file is located in src/LabtechSoftware/ConnectwisePsaSdk/config/config.php. You can simply copy what's in this and store it somewhere in your project, then include it when needed. Regardless, you will need to fill in the blanks for the credentials array.

3a) If you are taking advantage of PHP's autoloading/namespace functionality, make sure the SDK is in a location where it can be found by the namespace resolver you have. Then simply make a new instance of the factory class:

```<?php
use LabtechSoftware\ConnectwisePsaSdk\ConnectwiseApiFactory;

$sdk = new ConnectwiseApiFactory();
```

3b) If you are not using namespaces/autoloading, you will need to include the factory class in your PHP code. Example: 

```<?php
include path/to/sdk/src/LabtechSoftware/ConnectwisePsaSdk/ConnectwiseApiFactory.php
$sdk = new ConnectwiseApiFactory();
```

4) Now that we have an instance of the "factory" class ready to go, we can use the Service Ticket library. This is also where we will pass in the config array/file as mentioned in step 2: 

```<?php
// Get the config array how you prefer, we will need to pass it as an argument to the make() method
// make() accepts either a path (string) to the config file or the config array itself
$config = 'path/to/your/config.php';

// Get a new instance of the Service Ticket class (src/LabtechSoftware/ConnectwisePsaSdk/ServiceTicket.php)
$serviceTicketApi = $sdk->make('ServiceTicket', $config);

// Now you can use any of the methods in the Service ticket class as needed
// For example, we can get 10 service tickets from ConnectWise:
$tickets = $serviceTicketApi->findServiceTickets(10);
```