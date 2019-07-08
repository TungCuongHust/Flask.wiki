# HelloWorld cho Flask
from flask import Flask<br>
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'