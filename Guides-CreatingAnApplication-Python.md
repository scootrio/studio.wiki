# Creating A Python Application Using Scootr Studio

This guide will walk you through the creation of a simple RESTful API for user information using Scootr Studio. Our API will consist of two endpoints:

| Endpoint      | Method | Functionality                                                   |
| :------------ | :----- | :-------------------------------------------------------------- |
| `/users`      | `POST` | Create a new user in our database with a randomly generated ID. |
| `/users/{id}` | `GET`  | Get a single item from our database                             |

The items in this guide will have the following format:

| Property   | Type      | Description                                                                         |
| :--------- | :-------- | :---------------------------------------------------------------------------------- |
| `id`       | `integer` | An integer between 1000 and 9999 that represents the unique identifier of our user. |
| `name`     | `string`  | The name of the user.                                                               |
| `username` | `string`  | The username of the user.                                                           |
| `email`    | `string`  | The email address of the user.                                                      |

We will be using the **Python 3.8** runtime.

Throughout the guide, configuration input names will be given in _itallics_ and their values will be given in **bold**.

## 1. Setup General Configuration

The first thing we need to do is configure our Scootr application by setting the _name_ to **UserApplication**, _provider_ to **AWS**, and _region_ to **US WEST 2** using the inputs above the blueprint canvas in the Studio.

## 2. Create Our First HTTP Event

Since we are creating a RESTful API, we need to create some HTTP events that we can use to trigger our business logic. Drag an **External Event** from the resource bar to the left of the blueprint canvas and drop it onto the canvas. Then, set the _name_ of the External Event resource to **CreateUser** and give the event a _type_ of **HTTP**.

<!-- INSERT PICTURE HERE -->

Then we will configure our HTTP event by giving it a _URL_ of **`/users`** and _method_ of **`POST`**.

<!-- INSERT PICTURE HERE -->

## 3. Create Our First Event Handler

Now that we have an HTTP event configured, we need to create a Compute Resource to handle it. Drag a **Compute Resource** from the resource bar and drop it onto the blueprint canvas. Then, set the _name_ of the Compute Resource to **CreateUserHandler** and set the _runtime_ to **Python 3.8**.

<!-- INSERT PICTURE HERE -->

In the code editor inside the Code tab pane, we are going to place the Python code that will create a new user based on information we get from the request body. Copy and paste the code below into the code editor:

```python
import boto3
from botocore.exceptions import ClientError
import os
import json
from random import random
from math import floor
import decimal

def endpoint(event, context):
    """
    This is the entrypoint for our logic.
    """
    # Create our Document Client
    client = boto3.resource('dynamodb')

    # We will come back to the `CreateUserToStorageRef` environment
    # variables
    table = client.Table(os.getenv('CreateUserToStorageRef'))

    # Generate a (non-secure) random ID for our new item
    id = floor(random() * 10000)

    # We need to parse the request body, which is a JSON formatted
    # string
    body = json.loads(event["body"])

    # Create the item
    item = {
        "id": id,
        "name": body["name"],
        "username": body["username"],
        "email": body["email"]
    }

    # Make the request
    try:
        # Add the item to the database
        table.put_item(
            Item=item
        )
        return create_json_response(201, item)
    except ClientError as e:
        return create_json_response(500, {
            "message": "Failed to create user",
            "details": str(e)
        })

class CustomJsonEncoder(json.JSONEncoder):
    """
    This is a custom class that allows the `json` library to encode decimal types without
    throwing an error. The encoder is used in the `create_json_response` method below.
    """
    def default(self, obj):
        if isinstance(obj, decimal.Decimal):
            return str(obj)
        # Let the base class default method raise the TypeError
        return json.JSONEncoder.default(self, obj)

def create_json_response(code, body = {}, headers = {}):
    """
    Creates the AWS Lambda response necessary for responding to API Gateway events when
    the response body is formatted as JSON.
    """
    original_headers = {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Headers": "*"
    }
    original_headers.update(headers)
    return {
        "statusCode": code,
        "headers": original_headers,
        "body": json.dumps(body, cls=CustomJsonEncoder)
    }
```

## 4. Create Our Storage Resource

Now we need a place to store our user data. Since we are using AWS, we are going to use their DynamoDB key-value store for our database. Drag a **Storage Resource** from the resource panel onto the canvas. Give it a _name_ of **UserStorage** and set it's _type_ to **Key-Value**.

<!-- INSERT PICTURE HERE -->

Set the _database engine_ to **DynamoDB** and the _collection name_ to **Users**. Then, set the _primary key name_ to **`id`** and set the _primary key type_ to **Number**.

<!-- INSERT PICTURE HERE -->

## 5. Add Connections

At this point, we have a valid External Event of type HTTP, a Compute Resource, and a Storage Resource. But, in order to do anything userful, we need to connect them all together. We'll start by creating a **Trigger** from our **CreateUser** event to our **CreateUserHandler** Compute resource.

Click on the gray dot to the right of the **CreateUser** event and drag the connection to the dot to the left of the **CreateUserHandler**.

<!-- INSERT PICTURE HERE -->

Next, we will add a **Reference** from our **CreateUserHandler** to the **UserStorage** resource. Click on the gray dot to the right of the **CreateUserHandler** Compute resource and drag the connection to the dot to the left of the **UserStorage** resource.

<!--- INSERT PICTURE HERE -->

Then, configure the Reference to have a _name_ of **CreateUserToStorageRef** and set the _allowed action_ to **Create**.

<!-- INSERT PICTURE HERE -->

Remember how in our code from Step 3 above we had the following code that we used to get our DynamoDB client?

```python
table = client.Table(os.getenv('CreateUserToStorageRef'))
```

Notice how the `CreateUserToStorageRef` environment variable is named the same as our Reference from the **CreateUserHandler** resource to the **UserStorage** resource. The library behind the scenes of the Studio makes the resource identifier we need for the `TableName` property available to us as this environment variable. Since the library is generating our resources for us, we can't always predict what it will be, but the library will make sure that our code functions no matter what the generated name is so long as we use this environment variable.

## 5. Deploy and Test Our First Endpoint

Congratulations! You've created your first request/response chain in Scootr Studio! Let's deploy it so that we can test how it works. Click on the **Deploy** button in the toolbar above the blueprint canvas.

<!-- INSERT PICTURE HERE -->

You'll be able to see status updates about your deployment in the left of the status bar at the bottom of the application (bottom left of the screen). Once the deployment has finished, the loading circle will disappear and a message indicating the deployment success will appear.

Now let's test our endpoint. Click on the **CreateUser** event and then click on the "Test" tab to open the event testing pane. Enter the following as our _request body_ for our test:

```json
{
  "name": "Luke Skywalker",
  "username": "masterjedi",
  "email": "skywalker@starwars.com"
}
```

Then, click on the "Send Request" button and take note of the response. You should see the following (minus header values):

```text
HTTP/1.1 201 Created

{
    "id": <integer>,
    "name": "Luke Skywalker",
    "username": "masterjedi",
    "email": "skywalker@starwars.com"
}
```

Make note of the returned `id`. We will be using it later.

## 6. Create Our Second HTTP Event and Handler

Now let's add our second API endpoint to the application. Drag and drop another **External Event** onto the canvas, give it a _name_ of **GetUser** and a _type_ of **HTTP**. Set the _url_ to **`/users/{id}`** and the _method_ to **`GET`**.

<!-- INSERT PICTURE HERE -->

Drag and drop another **Compute** resource onto the canvas and give it a _name_ of **GetUserHandler** and a _runtime_ of **Python 3.8**. Use the following as the code for this Compute resource:

```python
import boto3
from botocore.exceptions import ClientError
import os
import json
import decimal

def endpoint(event, context):
    """
    This is the entrypoint for our logic.
    """
    # Create our Document Client
    client = boto3.resource('dynamodb')

    # We will come back to the `CreateUserToStorageRef` environment
    # variables
    table = client.Table(os.getenv('GetUserToStorageRef'))

    # Get the id from the path parameters. It will be string, so we
    # need to convert it to a number since that is the type of the
    # key in our database
    id = int(event["pathParameters"]["id"])

    # Make the request
    try:
        # Add the item to the database
        response = table.get_item(
            Key={
                "id": id
            }
        )
        return create_json_response(200, response["Item"])
    except ClientError as e:
        return create_json_response(500, {
            "message": "Failed to get user",
            "details": str(e)
        })

class CustomJsonEncoder(json.JSONEncoder):
    """
    This is a custom class that allows the `json` library to encode decimal types without
    throwing an error. The encoder is used in the `create_json_response` method below.
    """
    def default(self, obj):
        if isinstance(obj, decimal.Decimal):
            return str(obj)
        # Let the base class default method raise the TypeError
        return json.JSONEncoder.default(self, obj)

def create_json_response(code, body = {}, headers = {}):
    """
    Creates the AWS Lambda response necessary for responding to API Gateway events when
    the response body is formatted as JSON.
    """
    original_headers = {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Headers": "*"
    }
    original_headers.update(headers)
    return {
        "statusCode": code,
        "headers": original_headers,
        "body": json.dumps(body, cls=CustomJsonEncoder)
    }
```

## 7. Create Another Trigger and Reference

Create another **Trigger** by connectiong the **GetUser** event to the **GetUserHandler** Compute resource. Then, create a **Reference** by connecting the **GetUserHandler** resource to the **UserStorage** resource we created in Step 4. For this new Reference, give it a _name_ of **GetUserToStorageRef** and set the _allowed action_ to **Read**.

<!-- At this point, your blueprint canvas should look similar to the following: -->

<!-- INSERT PICTURE HERE -->

## 8. Deploy and Test

Click on the "Deploy" button again to deploy the changes you've made to your application to the cloud. Once the deployment has completed, click on the **GetUser** event and then click on the "Test" tab. Enter the ID from your original test of the **CreateUser** event as the value for the `id` path parameter.

> If you didn't save or don't remember the ID, you can always create a new User by testing the **CreateUser** event again.

Click on "Send Request". You should see a response similar to the one below (minus headers):

```text
HTTP/1.1 200 OK

{
    "id": <integer>,
    "name": "Luke Skywalker",
    "username": "masterjedi",
    "email": "skywalker@starwars.com"
}
```

## Conclusion

[aws-driver]: https://github.com/scootrio/scootr-aws/wiki

And that's it! You've successfully created a simple RESTful API for user information using Scootr Studio. Feel free to extend your user application by adding more endpoints for updating a user, deleting a user, and getting a list of all the users. You may find the [Scootr AWS Driver][aws-driver] documentation helpful for implementing these additional functionalities.
