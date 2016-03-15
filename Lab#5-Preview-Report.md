# Topics
1. Accelerometers
2. Web framework like ruby on rails, django, etc.

# Introduce the accelermeters
## introduction
  An accelerometer measures proper acceleration, which is the acceleration it experiences relative to freefall and is the acceleration felt by people and objects. Put another way, at any point in spacetime the equivalence principle guarantees the existence of a local inertial frame, and an accelerometer measures the acceleration relative to that frame.Such accelerations are popularly measured in terms of g-force.

  Single- and multi-axis models of accelerometer are available to detect magnitude and direction of the proper acceleration, as a vector quantity, and can be used to sense orientation (because direction of weight changes), coordinate acceleration, vibration, shock, and falling in a resistive medium.

# Introduce Web framework use AngularJS for example
## introduction
  AngularJS is an open-source web application framework mainly maintained by Google and by a community of individuals and corporations to address many of the challenges encountered in developing single-page applications.

  It aims to simplify both the development and the testing of such applications by providing a framework for client-side model–view–controller (MVC) and model–view–viewmodel (MVVM) architectures, along with components commonly used in rich Internet applications.

The AngularJS framework works by first reading the HTML page, which has embedded into it additional custom tag attributes. Angular interprets those attributes as directives to bind input or output parts of the page to a model that is represented by standard JavaScript variables. The values of those JavaScript variables can be manually set within the code, or retrieved from static or dynamic JSON resources.

AngularJS's design goals include:

1. to decouple DOM manipulation from application logic. The difficulty of this is dramatically affected by the way the code is structured.

2. to decouple the client side of an application from the server side. This allows development work to progress in parallel, and allows for reuse of both sides.

3. to provide structure for the journey of building an application: from designing the UI, through writing the business logic, to testing.

# Related parts of our lab

In our lab, we will construct a platform for sensor data acquisition based on our Nitrogen6X board. 
The platform includes another micro-controller board (FRDM-KL25Z) with a 3D accelerometer and a touch sensor, httpd servers on Nitrogen6X, programs that fetch sensor data, and also a dynamic web page to display the data graphically.

So these items which is mentioned above will be very important tool in our lab. 




# question about the topic or our lab
Why there are so many different kind of Web framework and what's the difference between these framework in practice ?