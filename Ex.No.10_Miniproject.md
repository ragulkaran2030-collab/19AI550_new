# Ex.No: 10  Implementation of 2D/3D game -------------------
### DATE: 8-12-2026                                                                        
### REGISTER NUMBER : 212225040171
### AIM: 
To develop a 3D Football Game using Unity with player movement, football kicking, goal detection, and score management.
### Algorithm:
```
1.Start the Unity application.
2.Create a new 3D game project.
3.Create the football ground using a Plane.
4.Create the player using a Capsule.
5.Create a Football using a Sphere.
6.Add Rigidbody and Collider components to the Football.
7.Write a C# script to control player movement.
8.Implement football kicking functionality using the Space key.
9.Create goalposts and a GoalZone using appropriate GameObjects.
10.Implement a GoalDetector script to detect when the football enters the goal.
11.Create a Canvas and ScoreText using TextMeshPro.
12.Create a UIManager script to update the scoreboard.
13.Connect the UIManager and Football objects to the GoalDetector.
14.Run the game and test the player movement, kicking, and goal-scoring functionality

```  
### Program:

Program 1: PlayerController.cs
using UnityEngine;
```
public class PlayerController : MonoBehaviour
{
    public float moveSpeed = 5f;

    void Update()
    {
        float h = Input.GetAxis("Horizontal");
        float v = Input.GetAxis("Vertical");

        Vector3 movement = new Vector3(h, 0, v);

        transform.Translate(
            movement * moveSpeed * Time.deltaTime
        );
    }
}
```

Program 2: UIManager.cs
using UnityEngine;
```
using TMPro;

public class UIManager : MonoBehaviour
{
    public TMP_Text scoreText;
    private int score = 0;

    void Start()
    {
        UpdateScore();
    }

    public void AddGoal()
    {
        score++;
        UpdateScore();
    }

    void UpdateScore()
    {
        scoreText.text = "Score: " + score;
    }
}
```
Program 3: GoalDetector.cs
```
using UnityEngine;

public class GoalDetector : MonoBehaviour
{
    public UIManager uiManager;
    public Rigidbody football;

    private Vector3 startPosition;

    void Start()
    {
        startPosition = football.position;
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Football"))
        {
            uiManager.AddGoal();

            football.linearVelocity = Vector3.zero;
            football.angularVelocity = Vector3.zero;

            football.position = startPosition;
        }
    }
}
```
### Output:

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/c7770dce-2fa7-4690-a280-c525e9c815b8" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/b8977bf2-d7a1-40a5-9b92-f11e9b507e47" />

### Result:
Thus, the 3D Football Game was successfully developed using Unity with player movement, football kicking, goal detection, and scoreboard management using C# scripting and game AI concepts.
