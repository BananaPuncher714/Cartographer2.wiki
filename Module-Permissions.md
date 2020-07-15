Cartographer2 offers permission builders, that allow your module to easily set up permissions programmatically. For more information, take a look at the [PermissionBuilder](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/permission/PermissionBuilder.html).

```java
public class ExampleModule extends Module {
  private Permission userPerm1;
  private Permission userPerm2;
  private Permission userPerm3;
  private Permission adminPerm;

  @Override
  public void onEnable() {
    userPerm1 = new PermissionBuilder( "example.module.permission.user.perm1" ).setDefault( PermissionDefault.TRUE ).register().build();
    userPerm2 = new PermissionBuilder( "example.module.permission.user.perm1" ).setDefault( PermissionDefault.TRUE ).register().build();
    userPerm3 = new PermissionBuilder( "example.module.permission.user.perm1" ).setDefault( PermissionDefault.TRUE ).register().build();
    adminPerm = new PermissionBuilder( "example.module.permission.admin" ).setDefault( PermissionDefault.OP )
        .addChild( userPerm1, true )
        .addChild( userPerm2, true )
        .addChild( userPerm3, true )
        .register()
        .build();
  }
}
```

---

# **[Next: Locales](https://github.com/BananaPuncher714/Cartographer2/wiki/Module-Locales)**