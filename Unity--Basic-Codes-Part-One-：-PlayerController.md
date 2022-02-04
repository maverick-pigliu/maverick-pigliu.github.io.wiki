### UNITY BASIC CODES 

PART ONE:

Firstly, creating a new folder to contain Scripts is always essential to start a new project.

After that, we need to figure out what function we want to achieve and how to get it done, in other words, the **purpose** and the **method**.

In unity, we use C# language to build up our game.

And in this part, we are trying to give you some ways to **let the player to control the objects in a game** (purpose) in detail.

### Move

To move a object, we need to define two factors: the direction and the speed.

We can use the vector to describe the direction. 


If we need the object to move forward, 
we can use vector3:（0，0，1) to direct this object
(noticed that in unity the z axis directs forwards & backwards)

```ruby
transform.Translate(0，0，1);
```

or in another way：

```ruby
transform.Translate（Vector3.forward）;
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

