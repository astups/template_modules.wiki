# Installer

Pour installer le module velocity control il faut un workspace catkin fonctionnel[1].

De plus il faut installer le template [simplified_ros](https://github.com/astups/template/wiki/simplified_ros).

```
> cd <workspace_ros>/src
> git clone http://github.com/astups/template_modules.git
> cd <workspace_ros>        (il faut finir au niveau du workspace)
> catkin_make -DCMAKE_MODULE_PATH=<some/path/ voir en dessous>/share/cmake/Modules
```

Le path à fournir est celui dans lequel est installer simplified_ros. *Si le path est celui conseillé alors l'option devient : -DCMAKE_MODULE_PATH=~/STAGING/share/cmake/Modules*


---

[1]: Instructions pour créer un workspace catkin: [ici](http://wiki.ros.org/fr/ROS/Tutorials/InstallingandConfiguringROSEnvironment)