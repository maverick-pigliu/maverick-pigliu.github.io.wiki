### UNITY BASIC CODES 

PART ONE:

Firstly, creating a new folder to contain Scripts is always essential to start a new project.

After that, we need to figure out what function we want to achieve and how to get it done, in other words, the **purpose** and the **method**.

In unity, we use C# language to build up our game.

And in this part, we are trying to give you some ways to **let the player to control the objects in a game** (PURPOSE) in detail.

### Move

To move a object, we need to define two factors: the direction and the speed.

We can use the vector to describe the direction. 


If we need the object to **move forward**(PURPOSE), 

we can use vector3:（0，0，1) to direct this object
(noticed that in unity the z axis directs forwards & backwards)

```ruby
transform.Translate(0，0，1);
```

or in another way：

```ruby
transform.Translate（Vector3.forward）;
```

Base **right（or left）movement** on input(PURPOSE) 

```ruby

public float turnSpeed;
public float horizontalInput;

void Update()
{
    horizontalInput = Input.GetAxis("Horizontal");

    transform.Translate(Vector3.right * Time.deltaTime * turnSpeed * horizontalInput);
}

```

**Keep the object inbounds**(PURPOSE)

```ruby
public float xRange = 20;

void Update()
{
    if(translate.position.x < -xRange)
    {
        transform.position = new Vector3(-xRange, transform.position.y, transform.position,z);
    }
    if(translate.position.x > -xRange)
    {
        transform.position = new Vector3(xRange, transform.position.y, transform.position,z);
    }
}

```

After we define the direction, the speed of the object still out of control
we could update our codes to adjust them;

```ruby
public float speed = 20;

void Update()
{
    transform.Translate(Vector3.forward * Time.deltaTime * speed);
}

```

Sometimes **the player would like to control the speed of the object by the operations they made.**(Purpose) 

We could update our scripts trying to help the object react to the players operation.

```ruby
public float speed = 20;
public float forwardInput;

void Update()
{
    forwardInput = Input.GetAxis("Vertical")    
    transform.Translate(Vector3.forward * Time.deltaTime * speed * forwardInput);
}

```



In the game design, you might need a **camera to chasing the object you control**(PURPOSE) under many circumstances.

First add public GameObject player for the camera to assign. 

And select the camera attached with the FollowPlayer Scripts, then, drag the object you want to chase onto the empty player variable in the inspector for the camera.

The FollowPlayer Scripts have been shown as following:

```ruby
public GameObject player;
private Vector3 offset = new Vector3(0,5,-7);


void LateUpdate()
{
    transform.position = player.transform.position + offset;
}

```
LateUpdate is a useful way to avoid the jittering camera.

And you can define the distance between the object and the camera by changing the Vector3 offset.

# You can get the full script through https://github.com/maverick-pigliu/maverick-pigliu.github.io/blob/main/unity-codes/FollowPlayer.cs


