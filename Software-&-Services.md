# Programming Languages
This project utilized a the following programming languages:
* **C++:** used for interaction between Arduino & LCD display
* **HTML:** used for website layout
* **PHP:** used for website form processing & making location data available in JavaScript
* **JavaScript:** used for Google Maps
* **CSS:** used for website styling
* **JSON:** used for data persistence

# Arduino IDE
The Arduino IDE can be downloaded from the Arduino website for the platform you desire. It allowed me to program the Arduino micro controller via USB from my development machine.

# Amazon EC2
The website for the project was originally hosted through the University of Minnesota. Since I graduated during the development of this project, I had to move its hosting to somewhere else. I was interested in learning how to use AWS. I originally considered using S3 but quickly discovered it was only for hosting static websites and this is not a static website. I next considered using AWS Elastic Beanstalk for this but I was having trouble getting it to work with my website source. 

I wanted more control over the server environment so I configured a 64-bit Amazon Linux EC2 instance using [this](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Tutorials.WebServerDB.CreateWebServer.html) guide from Amazon. EC2 is the perfect choice for this project because everything I need falls in the [free tier](https://aws.amazon.com/s/dm/optimization/server-side-test/free-tier/free_np/). Not to mention, in the future I would like to implement a database to store entered location information instead of using a JSON file, and this would be fairly straightforward to do with EC2.