# The Player and The Gun:

## Player Script:

    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class PlayerMovement : MonoBehaviour
    {
    public float moveSpeed;
    public Rigidbody2D rb2d;
    private Vector2 moveInput;
    public Gun gun;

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

        if (Input.GetMouseButtonDown(0))
        {
            gun.Fire();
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

## Gun Script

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