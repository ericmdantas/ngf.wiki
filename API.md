## Boilerplate
```shell
# creates the boilerplate by answering some questions

$ ngf
```

## Simple file creator

<details>

##### Component
```shell
 # creates a new component called car_cmp

 $ ngf g component car_cmp --feat car
```

##### Directive
```shell
 # creates a new directive called on_car_created

 $ ngf g directive on_car_created --feat car
```

##### Model
```shell
 # creates a new model called car

 $ ngf g model car --feat car
```

##### Factory
```shell
 # creates a new factory called carFactory

 $ ngf g factory carFactory --feat car
```

##### Service
```shell
 # creates a new service called carService

 $ ngf g service carFactory --feat car
```

##### Module
```shell
 # creates a new module called car

 $ ngf g module car --feat car
```

##### Resource
```shell
 # creates a new resource called carResource

 $ ngf g resource carResource --feat car
```

##### View
```shell
 # creates a new view called carView

 $ ngf g resource carView --feat car
```

##### Style
```shell
 # creates a new style called carStyle

 $ ngf g style carStyle --feat car
```

##### Controller
```shell
 # creates a new controller called car_controller

 $ ngf g controller car_controller --feat car
```

##### Controller
```shell
 # creates a new decorator called car_decorator

 $ ngf g decorator car_decorator --feat car
```

##### Filter
```shell
 # creates a new filter called new_car_filter

 $ ngf g filter new_car_filter --feat car
```

##### Pipe
```shell
 # creates a new filter called new_car_pipe

 $ ngf g pipe new_car_pipe --feat car
```

##### Endpoint
```shell
 # creates a new endpoint called car

 $ ngf g endpoint car --feat car
```
</details>


## Multiple file creator

<details>

```shell
# creates new components called p1cmp, p2cmp, and p3cmp, 

$ ngf g cmp [p1cmp,p2cmp,p3cmp] --ft school
```

```shell
# creates a new component, model and service called professor

$ ngf g [cmp,mde,svc] professor --ft school
```

```shell
# creates a new component, model and service for the professor type (with different suffixes)

$ ngf g [cmp,mde,svc] [professor_cmp,_professor_model,professor_service] --ft school
```
</details>