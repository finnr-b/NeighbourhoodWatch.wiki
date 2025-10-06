# The Player and The Gun:

## Player Script:
This script allows the player to move up, down, left and right as well as fire their gun by clicking the left mouse button. I had used a simplified version of this script on Eclipsed Realms and Moving-In, but built upon it further with the implementation of a gun.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class PlayerMovement : MonoBehaviour
    {
    public float moveSpeed;
    public Rigidbody2D rb2d;
    private Vector2 moveInput;
    public Gun gun;

    public float fireRate = 0.1f;
    private float nextFireTime = 0f;

    Vector2 moveDirection;
    Vector2 mousePosition;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    private void Update()
    {
        // Movement and Gun Position
        moveInput.x = Input.GetAxisRaw("Horizontal");
        moveInput.y = Input.GetAxisRaw("Vertical");

        moveDirection = new Vector2(moveInput.x, moveInput.y).normalized;
        mousePosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);

        if (Input.GetMouseButton(0) && Time.time >= nextFireTime)
        {
            gun.Fire();
            nextFireTime = Time.time + fireRate;
        }
    }

    // This is where the fun begins
    private void FixedUpdate()
    {
        rb2d.velocity = moveInput * moveSpeed;
        Vector2 aimDirection = mousePosition - (Vector2) rb2d.position;
        float aimAngle = Mathf.Atan2(aimDirection.y, aimDirection.x) * Mathf.Rad2Deg - 90f;
        rb2d.rotation = aimAngle;
    }
    }

## Camera Follow:
This script lets the camera track the player's movements and follow them to ensure the player does not go off-screen.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class CameraFollow : MonoBehaviour
    {

    public GameObject objectToFollow;

    public float speed = 2.0f;

    void Update()
    {
        float interpolation = speed * Time.deltaTime;

        Vector3 position = this.transform.position;
        position.y = Mathf.Lerp(this.transform.position.y, objectToFollow.transform.position.y, interpolation);
        position.x = Mathf.Lerp(this.transform.position.x, objectToFollow.transform.position.x, interpolation);

        this.transform.position = position;
    }
    }

## Gun Script:
This script allows for the gun to fire a bullet at a specific speed.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class Gun : MonoBehaviour
    {
     public GameObject bulletPrefab;
     public Transform firePoint;
     public float fireForce = 20f;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    private void Update()
    {

    }

    public void Fire()
    {
        GameObject bullet = Instantiate(bulletPrefab, firePoint.position, firePoint.rotation);
        bullet.GetComponent<Rigidbody2D>().AddForce(firePoint.up * fireForce, ForceMode2D.Impulse);
    }
    }

## Bullet Script:
This script verifies how much damage it deals to enemies, how quickly it moves and also to make sure it despawns after a certain period of time if it hits nothing.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class Bullet : MonoBehaviour
    {
    public float damageAmount = 10f;
    public float bulletSpeed = 20f;

    // Start is called before the first frame update
    void Start()
    {
        Destroy(gameObject, 3f);
        // This is to prevent the bullet from staying spawned in forever if it doesn't hit any targets.
    }

    // Update is called once per frame
    private void Update()
    {

    }

    // Bullet Detection
    private void OnTriggerEnter2D(Collider2D other)
    {
        // Brute
        if (other.gameObject.TryGetComponent(out BruteHealth bruteComponent))
        {
            bruteComponent.TakeDamage(damageAmount);
            Destroy(gameObject);
        }

        if (other.gameObject.TryGetComponent(out EnemyHealth enemyComponent))
        {
            Destroy(gameObject);
        }
    }
    }

# The Menus:

## Main Menu:
With this script, the player can do two things. The player can start and quit the game at any time. The player will see the main menu as soon as the game application opens.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.SceneManagement;

    public class MainMenu : MonoBehaviour
    {
    // It's time to play the game.
    public void StartGame()
    {
        SceneManager.LoadScene("MainGame");
    }

    // Time to play something else.
    public void QuitGame()
    {
        Application.Quit();
        Debug.Log("The application has quit.");
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            Application.Quit();
            Debug.Log("The application has quit.");
        }
    }
    }

## Pause Menu:

The pause menu I have created can be activated by pressing Esc on the keyboard. In the menu, the player can:

* Restart the level

* Go back to the Main Menu

* Quit the game

      using System.Collections;
      using System.Collections.Generic;
      using UnityEngine;
      using UnityEngine.SceneManagement;

      public class PauseMenu : MonoBehaviour
      {
	  public GameObject pauseMenu;
	  public static bool isPaused;

	  // Start is called before the first frame update
	  void Start()
	  {
		  pauseMenu.SetActive(false);
	  }

	  // Update is called once per frame
	  void Update()
	  {
		  if (Input.GetKeyDown(KeyCode.Escape))
		  {
			  if (isPaused)
			  {
				  ResumeGame();
			}
			else
			{
				PauseGame();
			}
	   }
	  }

	  // Hold on a minute.
	  public void PauseGame()
	  {
		  pauseMenu.SetActive(true);
		  Time.timeScale = 0f;
		  isPaused = true;
	  }

	  // Ok, back to it.
	  public void ResumeGame()
	  {
		  pauseMenu.SetActive(false);
		  Time.timeScale = 1f;
		  isPaused = false;
	  }

	  // Ragequit
	  public void GoToMainMenu()
	  {
		  Time.timeScale = 1f;
		  SceneManager.LoadScene("MainMenu");
	  }

	  // Ragequit 2
	  public void QuitGame()
	  {
		  Application.Quit();
		  Debug.Log("The application has quit.");
	  }
      }

## Game Over Screen:

The Game Over Screen appears when the house reaches zero health. The screen presents the player with three options: 
* Restarting the game 
* Returning to the main menu
* Quitting the game application.

      using System.Collections;
      using System.Collections.Generic;
      using UnityEngine;
      using UnityEngine.SceneManagement;

      public class EndScreen : MonoBehaviour
      {
      // Try again!
      public void RestartGame()
      {
          SceneManager.LoadScene("MainGame");
      }

      // Back to Menu
      public void GoToMainMenu()
      {
          Time.timeScale = 1f;
          SceneManager.LoadScene("MainMenu");
      }

      // Time to play something else.
      public void QuitGame()
      {
          Application.Quit();
          Debug.Log("The application has quit.");
      }
      }