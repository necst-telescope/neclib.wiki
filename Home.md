Welcome to the neclib wiki!

<details><summary>Design Policy</summary>

- Must not depend on ROS
- Should attach type annotations
- Should test all public functions
- Should make parameters assignable not only on initialisation of the class but also while running if it's safe.
    - Instance variable
    - Class variable
    - Constructor (__init__ method) argument

</details>