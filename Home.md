# PhoneGap Workshop

## What you will learn:

- How to use different local data storage strategies.
- How to use several Cordova APIs such as Geolocation, Contacts, and Camera.
- How to handle specific mobile problems such as touch events, scrolling, styling, page transitions, etc.
- How to build an application using a single-page architecture and HTML templates.
- How to build (compile and package) an application locally using the Cordova CLI (Command Line Interface).

## Requirements

To complete this workshop, all you need is a code editor, a modern browser, and a connection to the Internet.

A working knowledge of HTML and JavaScript is assumed, but you don't need to be a JavaScript guru.

>A mobile device or a Mobile SDK is **not** a requirement for this tutorial. However, if you want to run and test the application on a mobile device or on an emulator for a mobile platform supported by Cordova, you need the Mobile SDK for that platform (iOS SDK, Android SDK, etc.) installed on your system. If you don't want to install a Mobile SDK, you'll be able to test your application in a browser on your computer.

## Setting Up the Workshop Files

1. Download the assets for the workshop [here](https://github.com/ccoenraets/phonegap-workshop-jquk2014/archive/master.zip) or clone the repository:

  ```
  git clone https://github.com/ccoenraets/phonegap-workshop-jquk2014
  ```

2. If you downloaded the zip file, unzip it on your file system in a folder where you keep your projects.

3. cd to the project directory

  ```
  cd phonegap-workshop-jquk2014-master
  ```

  or

  ```
  cd phonegap-workshop-jquk2014
  ```

## Part 1: Creating a Cordova Project

1. Make sure an up-to-date version of [Node.js](http://nodejs.org/) is installed on your system.

2. Open Terminal (Mac) or a Command window (Windows), and type the following command to install the Cordova CLI:

  ```
  npm install -g cordova
  ```

  or on a Mac:

  ```
  sudo npm install -g cordova
  ```

  If you already have Cordova installed on your computer, make sure you upgrade to the latest version:

  ````
  npm update -g cordova
  ````

3. Make sure you are in the phonegap-workshop-jquk2014 folder.

4. Create a project called "workshop"

  ```
  cordova create workshop com.yourname.workshop Workshop
  ```

5. Navigate to the project directory:

  ```
  cd workshop
  ```

6. Add the platforms you want to support. For example, to add support for iOS and Android, type:

  ```
  cordova platforms add ios
  cordova platforms add android
  ```

  > To install a platform, the corresponding SDK has to be instaled on your system. The Android SDK is available [here](http://developer.android.com/sdk). For Android you also need **ant**. Both the **android** and **ant** tools have to be available in your path.


7. Make sure you are in the "workshop" directory, and add basic plugins to your projects:

  ```
  cordova plugin add org.apache.cordova.device
  cordova plugin add org.apache.cordova.console
  ```

8. Examine the directory structure under workshop.



## Part 2: Building a Cordova Project

### iOS

You need the iOS SDK installed on your computer to build an iOS version of your application using the steps below.

```
cordova build ios
```

The project is built in the *workshop/platforms/ios* folder. Double-click **Workshop.xcodeproj** to open the project in XCode, and run it in the emulator or on your device.

You can also run the application in the iOS emulator directly from the command line. First install ios-sim:

```
sudo npm install -g ios-sim
```

Then run the application in the iOS emulator:

```
cordova emulate ios
```

### Android

You need the Android SDK installed on your computer to build an Android version of your application using the steps below.

To build the project in the workshop/platforms/android folder and run it on an Android device connected to your computer using a USB cable, type:

```
cordova run android
```

To build the project in the workshop/platforms/android folder and run it in the Android emulator, type:
```
cordova emulate android
```


## Part 3: Setting Up the Workshop Files

3. Delete the contents of your project's workshop/www folder.
4. Copy the contents of starter-www into your project's workshop/www folder.
5. Build and test your application: If you have a Mobile SDK installed on your system, repeat the steps in Part 2 above. If you don't, simply open index.html in a browser on your computer.
6. Type a few characters in the search box to search employees by name. Clicking an employee link doesn’t produce any result at this time.

> Step-by-step solutions are available in the **solutions** folder


## Part 4: Choosing a Local Storage Option

### Step 1: Explore different persistence mechanisms

Open the following files and explore the different persistence services:

1. js/services/memory/EmployeeService.js
1. js/services/json/EmployeeService.js
1. js/services/localstorage/EmployeeService.js
1. js/services/websql/EmployeeService.js

### Step 2: Test the application with different persistence mechanisms

The application is initially configured to work with the in-memory datastore. To change the local persistence mechanism for the application:

1. In **index.html**: instead of js/services/memory/EmployeeService.js, import the .js file for the service  of your choice, for example: js/services/websql/EmployeeService.js.

2. Test the application.

To test the JSON service, make sure the Node.js server provided as part of the materials is running:

1. Open a terminal or command window and navigate to the server directory:

  ```
  cd server
  ```

2. Install the server dependencies:

  ```
  npm install
  ```

3. Start the server

  ```
  node server
  ```

This sample server is only available when testing in the browser.



## Part 5: Using Native Notification

A default JavaScript alert gives away the fact that your application is not native. In this section, we set up the basic infrastructure to display native alerts when the application is running on a device, and fall back to default JavaScript alerts when it is running in the browser.

1. Make sure you are in the **workshop** directory and add the native dialogs plugin to your project:
  ```
  cordova plugin add org.apache.cordova.dialogs
  ```

2. In index.html, add the following script tag (as the first script tag at the bottom of the body):

  ```
  <script src="cordova.js"></script>
  ```

  >This instructs the Cordova CLI to inject a platform specific version of cordova.js at build time. In other words, cordova.js doesn't need to be (and shouldn't be) present in your project/www folder.

3. When running on a device with the navigator.notification object available (the dialogs plugin is installed), override the window.alert() function and replace its default implementation with a call to navigator.notification.alert(). Add this code to the "Event Registration" block:

  ```
  document.addEventListener('deviceready', function () {
      if (navigator.notification) { // Override default HTML alert with native dialog
          window.alert = function (message) {
              navigator.notification.alert(
                  message,    // message
                  null,       // callback
                  "Workshop", // title
                  'OK'        // buttonName
              );
          };
      }
  }, false);
  ```

4. Test the application: click the Help button.

  - When you run the application in the browser, you should see a standard browser alert.
  - When you run the application on your device, you should see a native alert.


## Part 6: Avoid the 300ms Click Delay

1. Test the application on your iOS device or in the iOS emulator: Tap the Help button, and notice the delay before the dialog appears.
  >This delay occurs because the operating system is waiting roughly 300ms to see if the user is going to tap the target again (and therefore perform a double-tap).

2. In index.html, add the following script tag:

  ```
  <script src="lib/fastclick.js"></script>
  ```

  FastClick is an open source library built by the Financial Times. More information here.

3. In app.js, register FastClick inside the deviceready event handler.

  ```
  FastClick.attach(document.body);
  ```

4. Test the application: Click the Help button. The message should now appear without delay.



## Part 7: Setting Up a Single-Page Application

A "Single-Page Application" is a web application that lives within a single HTML page. The "views" of the application are injected into and removed from the DOM as needed as the user navigates through the app. A single-page application architecture is particularly well suited for mobile apps:

- The absence of page refreshes provides a more fluid and closer to native experience.
- The UI is entirely created at the client-side with no dependency on a server to create the UI, making it an ideal architecture for applications that work offline.

In this section, we set up the basic infrastructure to turn Employee Directory into a single-page application.

1. In index.html: remove the HTML markup inside the body tag (**with the exception of the script tags**).

2. Inside the immediate function in app.js, define a function named renderHomeView() (right after the findByName function). Implement the function to programmatically add the Home View markup to the body element.

  ```
  function renderHomeView() {
      var html =
          "<h1>Directory</h1>" +
          "<input class='search-key' type='search' placeholder='Enter name'/>" +
          "<ul class='employee-list'></ul>";
      $('body').html(html);
      $('.search-key').on('keyup', findByName);
  }
  ```

3. Modify the data service initialization logic: when the service has been successfully initialized, call the renderHomeView() function to programmatically display the Home View.

  ```
  var service = new EmployeeService();
  service.initialize().done(function () {
      renderHomeView();
  });
  ```

4. Since you moved the registration of the keyup event inside the renderHomeView() function, make sure you remove the original event registration in the Event Registration section.

5. Since the Help button is no longer there, remove the click event handler for the help button (in the Event Registration section).

6. Test the application.


## Part 8: Using Handlebars Templates

Writing HTML fragments in JavaScript and programmatically inserting them into the DOM is tedious. It makes your application harder to write and harder to maintain. HTML templates address this issue by decoupling the UI definition (HTML markup) from your code. There are a number of great HTML template solutions, including Mustache.js, Handlebars.js, and Underscore.js to name a few.

In this section, we create two templates to streamline the code of the Employee Directory application. We use Handlebars.js but the same result can be achieved using the other HTML template solutions.

Modify index.html as follows:


1. Add a script tag to include the handlebars.js library:

  ````
  <script src="lib/handlebars.js"></script>
  ````

1. Create an HTML template to render the Home View. Add this script tag as the first child of the body tag:

  ````
  <script id="home-tpl" type="text/template">
      <header class="bar bar-nav">
          <h1 class="title">Directory</h1>
      </header>
      <div class="bar bar-standard bar-header-secondary">
          <input class='search-key' type="search"/>
      </div>
      <div class="content"></div>
  </script>
  ````

1. Create an HTML template to render the employee list. Add this script tag immediately after the previous one:

  ````
  <script id="employee-list-tpl" type="text/template">
      <ul class="table-view">
          {{#each this}}
          <li class="table-view-cell media">
              <a href="#employees/{{ id }}">
                  <img class="media-object pull-left" src="assets/pics/{{pic}}">
                  <div class="media-body">
                      {{firstName}} {{lastName}}
                      <p>{{title}}</p>
                  </div>
              </a>
          </li>
          {{/each}}
      </ul>
  </script>
  ````

1. Add ratchet.css and styles.css to the head of index.html

  ````
  <link href="assets/ratchet/css/ratchet.css" rel="stylesheet">
  <link href="assets/css/styles.css" rel="stylesheet">
  ````



Modify the immediate function in app.js as follows:


1. Immediately before the *service* variable declaration, declare two variables that hold the compiled version of the templates defined above:

  ````
  var homeTpl = Handlebars.compile($("#home-tpl").html());
  var employeeListTpl = Handlebars.compile($("#employee-list-tpl").html());
  ````

1. Modify renderHomeView() to use the homeTpl template instead of the inline HTML:

  ````
  function renderHomeView() {
      $('body').html(homeTpl());
      $('.search-key').on('keyup', findByName);
  }
  ````

1. Modify findByName() to use the employeeListTpl template instead of the inline HTML:

  ````
  function findByName() {
      service.findByName($('.search-key').val()).done(function (employees) {
          $('.content').html(employeeListTpl(employees));
      });
  }
  ````

1. Test the application.


### Fixing the Status Bar Issue on iOS7

1. Add the status bar plugin:

  ```
  cordova plugins add org.apache.cordova.statusbar
  ```

2. In app.js, add the following code at the top of the deviceready handler:

  ```
  StatusBar.overlaysWebView( false );
  StatusBar.backgroundColorByHexString('#ffffff');
  StatusBar.styleDefault();
  ```

3. Build the application again and test your application in the iOS emulator or on an iOS device.



## Part 9: Creating a View Class

It's time to provide the application with some structure. If we keep adding all the core functions of the application to the immediate function that bootstraps the app, it will very quickly grow out of control. In this section we create a HomeView object that encapsulates the logic to create and render the Home view.

### Step 1: Create the HomeView Class


1. Create a file named HomeView.js in the js directory, and define a HomeView constructor implemented as follows:

  ```
  var HomeView = function (service) {

  }
  ```


  >The constructor function takes the employee data service as an argument

2. HomeView uses a nested view to display the list of employees. Defining the list of employees as a separate view makes it reusable in other contexts. We will define EmployeeListView in Step 2 below. For now, define a local variable to keep track of the nested view.

  ```
  var HomeView = function (service) {

      var employeeListView;

  }
  ```

2. Define an initialize() function inside the HomeView constructor.
    - Define a div wrapper for the view. The div wrapper is used to attach the view-related events.
    - Instantiate the nested view (you'll define EmployeeListView in step 2).
    - Finally, invoke the initialize() function inside the HomeView constructor function.

  ```
  var HomeView = function (service) {

      var employeeListView;

      this.initialize = function () {
          // Define a div wrapper for the view. The div wrapper is used to attach events.
          this.$el = $('<div/>');
          this.$el.on('keyup', '.search-key', this.findByName);
          employeeListView = new EmployeeListView();
          this.render();
      };

      this.initialize();

  }
  ```

3. Move the renderHomeView() function from app.js to the HomeView class. To keep the view reusable, attach the HTML to the div wrapper (this.el) instead of the document body. Because the function is now encapsulated in HomeView, you can also rename it from renderHomeView() to just render().

  ```
  this.render = function() {
      this.$el.html(this.template());
      $('.content', this.$el).html(employeeListView.$el);
      return this;
  };
  ```

4. Move the findByName() function from app.js to HomeView and adjust it to work with the nested view.

  ```
  this.findByName = function() {
    service.findByName($('.search-key').val()).done(function(employees) {
        employeeListView.setEmployees(employees);
    });
  };
  ```


### Step 2: Create the EmployeeListView

Create a file named EnployeeListView.js in the js directory, and define it as follows:

  ```
  var EmployeeListView = function () {

      var employees;

      this.initialize = function() {
          this.$el = $('<div/>');
          this.render();
      };

      this.setEmployees = function(list) {
          employees = list;
          this.render();
      }

      this.render = function() {
          this.$el.html(this.template(employees));
          return this;
      };

      this.initialize();

  }
  ```

### Step 3: Using the Home View

1. In index.html, add script tags to include EmployeeListView.js and HomeView.js (just **before** the script tag for app.js):

  ```
  <script src="js/EmployeeListView.js"></script>
  <script src="js/HomeView.js"></script>
  ```


1. In app.js, remove the renderHomeView() function.

1. Remove the findByName() function.

1. Modify the templates initialization. Instead of declaring them as local variables, add them to the prototype of their respective classes:

  ```
  HomeView.prototype.template = Handlebars.compile($("#home-tpl").html());
  EmployeeListView.prototype.template = Handlebars.compile($("#employee-list-tpl").html());

  ```

1. Modify the service  initialization logic to display the Home View when the service  has been successfully initialized. Pass the service  as an argument to the Home View constructor.

  ```
  service.initialize().done(function () {
      $('body').html(new HomeView(service).render().$el);
  });
  ```

1. Test the application


## Part 10: View Routing

In this section, we add an employee details view. Since the application now has more than one page, we also add a simple view routing mechanism.

### Step 1: Create the employee template

Open index.html and add a template to render a detailed employee view:

  ```
  <script id="employee-tpl" type="text/template">
      <header class="bar bar-nav">
          <a class="btn btn-link btn-nav pull-left" href="#">
              <span class="icon icon-left-nav"></span>
          </a>
          <h1 class="title">Employee</h1>
      </header>
      <div class="content">
          <div class="card">
              <ul class="table-view">
                  <li class="table-view-cell media">
                      <img class="media-object pull-left" src="assets/pics/{{pic}}">
                      <div class="media-body">
                          {{ firstName }} {{ lastName }}
                          <p>{{ title }}</p>
                      </div>
                  </li>
                  <li class="table-view-cell media">
                      <a href="tel:{{ officePhone }}" class="push-right">
                          <span class="media-object pull-left icon icon-call"></span>
                          <div class="media-body">
                              Call Office
                              <p>{{ officePhone }}</p>
                          </div>
                      </a>
                  </li>
                  <li class="table-view-cell media">
                      <a href="tel:{{ cellPhone }}" class="push-right">
                          <span class="media-object pull-left icon icon-call"></span>
                          <div class="media-body">
                              Call Cell
                              <p>{{ cellPhone }}</p>
                          </div>
                      </a>
                  </li>
                  <li class="table-view-cell media">
                      <a href="sms:{{ cellPhone }}" class="push-right">
                          <span class="media-object pull-left icon icon-sms"></span>
                          <div class="media-body">
                              SMS
                              <p>{{ cellPhone }}</p>
                          </div>
                      </a>
                  </li>
                  <li class="table-view-cell media">
                      <a href="mailto:{{ email }}" class="push-right">
                          <span class="media-object pull-left icon icon-mail"></span>
                          <div class="media-body">
                              Email
                              <p>{{ email }}</p>
                          </div>
                      </a>
                  </li>

              </ul>
          </div>
      </div>
  </script>
  ```

### Step 2: Create the EmployeeView class

1. Create a file named EmployeeView.js in the js directory, and define it as follows:

  ```
  var EmployeeView = function(employee) {

      this.initialize = function() {
          this.$el = $('<div/>');
      };

      this.render = function() {
          this.$el.html(this.template(employee));
          return this;
      };

      this.initialize();

  }
  ```

2. In index.html, add a script tag to include EmployeeView.js (just **before** the script tag for app.js):

  ```
  <script src="js/EmployeeView.js"></script>
  ```


### Step 3: Implement View Routing

1. In index.html, add a script tag to include router.js (just **after** the script tag for jquery.js):

  ```
  <script src="lib/router.js"></script>
  ```

1. Open app.js. Add the compiled employee template to the prototype of EmployeeView:

  ```
  EmployeeView.prototype.template = Handlebars.compile($("#employee-tpl").html());
  ```

1. Define the two routes used in the application:

  ```
  service.initialize().done(function () {
      router.addRoute('', function() {
          $('body').html(new HomeView(service).render().$el);
      });

      router.addRoute('employees/:id', function(id) {
          service.findById(parseInt(id)).done(function(employee) {
              $('body').html(new EmployeeView(employee).render().$el);
          });
      });

      router.start();
  });
  ```

1. Test the application.


## Part 11: Sliding Pages with CSS Transitions

Modify index.html as follows:

1. Add pageslider.css inside the head tag in index.html:

  ```
  <link href="assets/css/pageslider.css" rel="stylesheet">
  ```


2. Add a script tag to include the pageslider.js library (**after** jquery.js):

  ```
  <script src="lib/pageslider.js"></script>
  ```

  >PageSlider is a micro library I host on GitHub <a href="https://github.com/ccoenraets/PageSlider">here</a>.


Modify app.js as follows:

1. In the Local Variables section, declare an instance of the PageSlider object as follows:

  ```
  var slider = new PageSlider($('body'));
  ```

1. In the routes, replace the calls to $('body').html() with calls to slider.slidePage() passing the same argument to the function.

  ```
  slider.slidePage(new HomeView(service).render().$el);

  ```

  and

  ```
  slider.slidePage(new EmployeeView(employee).render().$el);
  ```


## Part 12: Using the Location API

In this section, we add the ability to tag an employee with his/her location information. In this sample application, we display the raw information (longitude/latitude) in an alert. In a real-life application, we would typically save the location in the database as part of the employee information and show it on a map.

> The code below works when running the application as a Cordova app on your device. It should also work in Chrome on the desktop when the page is served with the http:// protocol, and in Firefox, regardless of the protocol (http:// or file://).


1. Add the geolocaton plugin to your project
[bash]cordova plugin add org.apache.cordova.geolocation[/bash]

1. In index.html, add the following list item to the employee-tpl template:

  ```
  <li class="table-view-cell media">
      <a hre="#" class="push-right add-location-btn">
          <span class="media-object pull-left"></span>
          <div class="media-body">
              Add location
          </div>
      </a>
  </li>
  ```

1. In the initialize() function of EmployeeView, register an event listener for the click event of the *Add Location* list item.

  ```
  this.$el.on('click', '.add-location-btn', this.addLocation);
  ```

  Make sure you add this line as the last line of the initialize() function (after this.$el is assigned).

1. In EmployeeView, define the *addLocation* event handler as follows:

  ```
  this.addLocation = function(event) {
      event.preventDefault();
      navigator.geolocation.getCurrentPosition(
          function(position) {
              alert(position.coords.latitude + ',' + position.coords.longitude);
          },
          function() {
              alert('Error getting location');
          });
      return false;
  };
  ```

1. Test the Application

## Part 13: Using the Contacts API

In this section, we use the Cordova Contacts API to provide the user with the ability to add an employee to the device's contact list.

> The code below only works when running the application on your device as a Cordova app. In other words, you can't test it in a browser on your computer.


1. Add the contacts plugin to your project
[bash]cordova plugin add org.apache.cordova.contacts[/bash]

1. In index.html, add the following list item to the employee template:

  ```
  <li class="table-view-cell media">
      <a hre="#" class="push-right add-contact-btn">
          <span class="media-object pull-left"></span>
          <div class="media-body">
              Add to contacts
          </div>
      </a>
  </li>
  ```

1. In the initialize() function of EmployeeView, register an event listener for the click event of the *Add to Contacts* list item:

  ```
  this.$el.on('click', '.add-contact-btn', this.addToContacts);
  ```

1. In EmployeeView, define the <em>addToContacts</em> event handler as follows:

  ```
  this.addToContacts = function(event) {
      event.preventDefault();
      console.log('addToContacts');
      if (!navigator.contacts) {
          alert("Contacts API not supported", "Error");
          return;
      }
      var contact = navigator.contacts.create();
      contact.name = {givenName: employee.firstName, familyName: employee.lastName};
      var phoneNumbers = [];
      phoneNumbers[0] = new ContactField('work', employee.officePhone, false);
      phoneNumbers[1] = new ContactField('mobile', employee.cellPhone, true);
      contact.phoneNumbers = phoneNumbers;
      contact.save();
      return false;
  };
  ```

1. Test the Application

## Part 14: Using the Camera API

In this section, we use the Cordova Camera API to provide the user with the ability to take a picture of an employee, and use that picture as the employee's picture in the application. We do not persist that picture in this sample application.

> The code below only works when running the application on your device as a Cordova app. In other words, you can't test it in a browser on the desktop.


1. Add the camera plugin to your project

  ```
  cordova plugin add org.apache.cordova.camera
  ```

1. In index.html, add the following list item to the employee template:

  ```
  <li class="table-view-cell media">
      <a hre="#" class="push-right change-pic-btn">
          <span class="media-object pull-left"></span>
          <div class="media-body">
              Change Picture
          </div>
      </a>
  </li>
  ```

1. In the initialize() function of EmployeeView, register an event listener for the click event of the Change Picture list item:

  ```
  this.$el.on('click', '.change-pic-btn', this.changePicture);
  ```

1. In EmployeeView, define the changePicture event handler as follows:

  ```
  this.changePicture = function(event) {
      event.preventDefault();
      if (!navigator.camera) {
          alert("Camera API not supported", "Error");
          return;
      }
      var options =   {   quality: 50,
                          destinationType: Camera.DestinationType.DATA_URL,
                          sourceType: 1,      // 0:Photo Library, 1=Camera, 2=Saved Album
                          encodingType: 0     // 0=JPG 1=PNG
                      };

      navigator.camera.getPicture(
          function(imageData) {
              $('.employee-image', this.el).attr('src', "data:image/jpeg;base64," + imageData);
          },
          function() {
              alert('Error taking picture', 'Error');
          },
          options);

      return false;
  };
  ```

1. Test the Application
