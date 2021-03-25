It's recognized [1, 2] that the best way to handle long-running tasks is to use a task queue, allowing separation of the middle layer (API server) and the execution server. But as we're trying to get an MVP out for feedback, it's not unreasonable to use a less-than-perfect solution for the interim. Here's a few ideas for discussion:

### Continue to treat execute() as synchronous but stream back status information
We've been operating (at the API server) with a model of _receive request, do work, return with data_. But both Flask and JS support streaming data














    
[1] https://flask.palletsprojects.com/en/1.1.x/patterns/celery/   
[2] https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-xxii-background-jobs   