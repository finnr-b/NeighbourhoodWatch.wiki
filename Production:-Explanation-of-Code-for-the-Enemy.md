# Health Bar:
This is a general health bar script. It can be used for any enemy or object, but I chose to use it specifically for the brute. The health bar updates every frame whenever damage is taken. I've also ensured that the health bar is always above the enemy instead of in the middle or below the enemy.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using UnityEngine.UI;

    public class HealthBar : MonoBehaviour
    {
     [SerializeField] private Slider slider;
     [SerializeField] private new Camera camera;
     [SerializeField] private Transform target;
     [SerializeField] private Vector3 offset;


    public void UpdateHealthBar(float currentValue, float maxValue)
    {
        slider.value = currentValue / maxValue;
    }

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    private void Update()
    {
        transform.rotation = camera.transform.rotation;
        transform.position = target.position + offset;
    }
    }

# Enemies:

## Basic Enemy:

This basic enemy is meant to be fast-moving but easy to kill, and it doesn't deal much damage to the house.

### Enemy Walk:

This script gets the basic enemy to walk to a certain point in the map and despawn when it collides with the house. It also contains a damage float, which gets the enemy to damage the house for a set amount, as well as despawning afterwards.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class EnemyWalk : MonoBehaviour
    {
    public Vector3 startingPoint;
    public Vector3 targetPoint;
    public float speed = 1.5f;
    public float damageAmount = 10f;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        transform.position = Vector3.MoveTowards(transform.position, targetPoint, speed * Time.deltaTime);
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.gameObject.TryGetComponent(out HouseHealth houseComponent))
        {
            Destroy(gameObject);
        }
    }
    }

### Basic Enemy Health:

This script acts as the health for my basic enemy. The enemy spawns in at max health and, upon colliding with the bullet from the player's gun, will take damage and lose health. If the player keeps shooting, the basic enemy will eventually die.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class EnemyHealth : MonoBehaviour
    {
    public float health = 100f;
    public float maxHealth = 100f;

    // Start is called before the first frame update
    void Start()
    {
        health = maxHealth;
    }

    // Update is called once per frame
    private void Update()
    {

    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.gameObject.name.Contains("Bullet"))
        {
            Bullet bulletScript = other.GetComponent<Bullet>();
            float damageAmount = 100f;

            if (bulletScript != null)
            {
                damageAmount = bulletScript.damageAmount;
            }

            TakeDamage(damageAmount);
        }
    }

    public void TakeDamage(float damageAmount)
    {
        health -= damageAmount;

        if (health <= 0)
        {
            Destroy(gameObject, .1f);
        }
    }
    }

### Enemy Spawning:

This script uses random empty game objects placed around the map as spawn points for the basic enemy. The enemy spawns into the environment every 3 seconds, but the interval can be changed to any other time. I've also added an array ([]) since there are multiple spawn points.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class RandomSpawner : MonoBehaviour
    {
    public Transform[] spawnPoints;
    public GameObject enemyPrefab;

    public float spawnInterval = 30f;

    // Start is called before the first frame update
    void Start()
    {
        StartCoroutine(SpawnEnemies());
    }

    IEnumerator SpawnEnemies()
    {
        while (true)
        {
            int randomSpawnPoint = Random.Range(0, spawnPoints.Length);

            Instantiate(enemyPrefab, spawnPoints[randomSpawnPoint].position, transform.rotation);

            yield return new WaitForSeconds(spawnInterval);
        }
     }

    // Update is called once per frame
    void Update()
    {

    }

    }

## Brute:

The Brute is a much tougher enemy variant than the basic enemy. It deals more damage to the house and has much more health than the basic enemy, although it walks much more slowly. 

###  Brute Walk:
This script is identical to the Enemy Walk script, but has been slightly modified to accommodate the Brute enemy type, with the movement speed and damage amount being altered.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class BruteWalk : MonoBehaviour
    {
     public Vector3 startingPoint;
     public Vector3 targetPoint;
     public float speed = 0.5f;
     public float damageAmount = 20f;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        transform.position = Vector3.MoveTowards(transform.position, targetPoint, speed * Time.deltaTime);
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.gameObject.TryGetComponent(out HouseHealth houseComponent))
        {
            Destroy(gameObject);
        }
    }
    }

###  Brute Health:

This script is identical to the Enemy Health script, with key differences being the health increase and references to the Health Bar script.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class BruteHealth : MonoBehaviour
    {
    public float health = 150f;
    public float maxHealth = 150f;

    [SerializeField] HealthBar healthBar;

    // Start is called before the first frame update
    void Start()
    {
        health = maxHealth;
        healthBar = GetComponentInChildren<HealthBar>();
        healthBar.UpdateHealthBar(health, maxHealth);
    }

    // Update is called once per frame
    private void Update()
    {

    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.gameObject.name.Contains("Bullet"))
        {
            Bullet bulletScript = other.GetComponent<Bullet>();
            float damageAmount = 25f;

            if (bulletScript != null)
            {
                damageAmount = bulletScript.damageAmount;
            }

            TakeDamage(damageAmount);
        }
    }

    public void TakeDamage(float damageAmount)
    {
        health -= damageAmount;
        healthBar.UpdateHealthBar(health, maxHealth);

        if (health <= 0)
        {
            Destroy(gameObject, .1f);
        }
    }
    }

###  Brute Spawn:
This script is nearly the exact same as the Enemy Spawn script. The array mentioned before has been removed, since the Brute doesn't spawn in as frequently as the Basic Enemy. The brute spawns inv every 60 seconds compared to the Basic Enemy spawning in every 3 seconds.

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class BruteSpawner : MonoBehaviour
    {
     public Transform spawnPoint;
     public GameObject brutePrefab;

    public float spawnInterval = 10f;

    // Start is called before the first frame update
    void Start()
    {
        StartCoroutine(SpawnBrute());
    }

    IEnumerator SpawnBrute()
    {
        while (true)
        {
            Instantiate(brutePrefab, spawnPoint.position, transform.rotation);

            yield return new WaitForSeconds(spawnInterval);
        }
    }

    // Update is called once per frame
    void Update()
    {

    }
    }