![test](https://www.srcmake.com/uploads/5/3/9/0/5390645/circleci-diagram_orig.jpg)


Continuous Integration (CI) - When pushing a code change, you want to know 
if the state of the code is still okay. (Ex. Does the code compile (build), and do all the tests pass.) 
Continuous Deployment (CD) - After making a code change (that hopefully
 passes your CI checks), deploy that code to whever it's meant to be.
 (Ex. Deploy a server to Heroku/AWS, or run a one-time job (ex. database migration).)

Our Sample Python Project
Let's create a file named "main.py" and add the following code to it:

def Add(a, b):
        return a + b
        
def SayHello():
        print("sup world from srcmake")

if __name__ == '__main__':
        SayHello()

..........................

# Import the Add function, and assert that it works correctly.
from main import Add

def TestAdd():
        assert Add(2,3) == 5
        print("Add Function works correctly")

if __name__ == '__main__':
        TestAdd()

--------------------

version: 2.1

jobs:
  build:
    working_directory: ~/circleci-python
    docker:
      - image: "circleci/python:3.6.4"
    steps:
      - checkout
      - run: python3 main.py
  test:
    working_directory: ~/circleci-python
    docker:
      - image: "circleci/python:3.6.4"
    steps:
      - checkout
      - run: python3 main-test.py

workflows:
  build_and_test:
    jobs:
      - build
      - test:
          requires:
            - build

[Explained in Video](https://youtu.be/4dp4JFpOpX0)