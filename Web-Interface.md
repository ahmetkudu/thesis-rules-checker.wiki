# Web Interface Research
We decided to use Python for our web interface as the library is also written in Python. As a result, we can focus on developing the interface without learning a new language. We wanted to see if we can use existing web development libraries to accelerate our progress instead of reinventing the wheel.

## Framework
There are many Python web frameworks, but we focused on [Django](https://www.djangoproject.com/) and [Flask](https://flask.palletsprojects.com/). Django is a popular framework for web development as it makes it easier to develop websites via its routing, templating, and ORM capabilities. Many Python web developers prefer Django, marketed as a solution for quickly creating sites. On the other hand, Flask is lightweight and more suitable for our needs. We will serve a single page and upload a file to be checked, which is later downloaded. Therefore we decided to use Flask for our web interface.

## Task Management
Uploading a file and waiting for it to be checked can take a long time, especially if the web server runs on limited resources or many users. Clicking upload and waiting without a response makes for bad UX, so we decided to look into task management. We decided to see if there was an efficient implementation before we tried to implement our method. We discovered that [task queues](https://www.fullstackpython.com/task-queues.html) are typically used for asynchronous computation in a web interface context. We decided to use Celery as it integrates into Flask without friction.

## Conclusion
We wanted to use Python libraries to help develop the web interface. We decided to use Flask as our framework for serving the website and communicating with our library, and Celery to manage the task queues.