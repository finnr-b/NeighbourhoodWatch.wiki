# Health Bar:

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

### Enemy Walk:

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

### Brute Walk:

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

## Brute Health:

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

## Brute Spawn:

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