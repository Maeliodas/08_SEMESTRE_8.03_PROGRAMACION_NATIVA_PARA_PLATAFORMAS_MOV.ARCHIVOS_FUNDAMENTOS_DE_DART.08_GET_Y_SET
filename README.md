El octavo archivo en dart, getters y setters, el codigo es el siguiente


```dart
void main() {
  final miCuadrado = Square(side: -5);
  
  /miCuadrado._side =3; //No deberia dejar ya que la variable es privada y por eso se creo setter/
  
  
  print('area: ${miCuadrado.area}');
}

class Square{
  double _side;
  
  Square ({required double side})
    : assert(side >=0, "El area es menor a 0"),//primer valor condición a cumplir y el segundo es mensaje de error si condición no se cumple
  _side = side;
            
  set side(double value){
    print('Nuevo valor $value');
    //validamos
    if (value < 0) throw 'El valor es >= 0';
    
    _side = value;
  }
    
  double get area {
    return _side * _side;
  }
}
//Set asigna un valor a un atributo no publico haciedonos conscientes de la asignación de ese valor
//Para indicar que una variable es privada basta con poner _variable
//Si queremos asignarle valor desde fuera a una variable privada se debe poner tipo variable despues {variable privada = variable privada (sin el _)}
```
Como podemos ver, se definiio una clase Square que protege su estado interno validando que el lado nunca sea negativo, usando encapsulamiento y controlando el acceso mediante getters y setters.
