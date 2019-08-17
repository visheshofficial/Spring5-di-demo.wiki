
### What are the three types of Dependency Injection
      • By Property
      • By Setter
      • By Constructor
### Which Type of Dependency Injection you should favor?
   By Constructor - This requires the dependency to be injected when the class is instantiate

### Can you use Dependency Injection against a private property in Spring?
    Yes, Spring will support this, and inject the dependency using reflection at runtime. However, this is     considered a VERY bad practice.

### Is it good practice to use concrete classes for dependency injection?
    No. You should use interfaces, which will allow the runtime environment to determine the implementation to inject.

### What is IoC?
    Inversion of Control - the runtime environment (or framework) which injects dependencies
