# Documentation

## `@Test  public void should_return_new_user() throws DuplicateInstanceException, InstanceNotFoundException`

Resuelve CU 1. Prueba para comprobar que un usuario puede darse de alta en la aplicación.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra positiva.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_create_new_user()`

Resuelve CU 1. Prueba para comprobar que un usuario no puede darse de alta en la aplicación si ya existe un usuario con el mismo correo electrónico.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_return_same_user() throws DuplicateInstanceException, IncorrectLoginException`

Resuelve CU 1.2. Prueba para comprobar que un usuario puede iniciar sesión en la aplicación.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra prositiva.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_login_with_invalid_id() throws InstanceNotFoundException`

Resuelve CU 1.2. Prueba para comprobar que un usuario no puede iniciar sesión en la aplicación si no se ha dado de alta previamente.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_login_with_wrong_email()`

Resuelve CU 1.2. Prueba para comprobar que un usuario no puede iniciar sesión en la aplicación si introduce mal el correo electrónico.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_login_with_wrong_password()`

Resuelve CU 1.2. Prueba para comprobar que un usuario no puede iniciar sesión en la aplicación si introduce mal la contraseña.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_return_updated_user() throws InstanceNotFoundException, DuplicateInstanceException`

Resuelve CU 1.1. Prueba para comprobar que un usuario puede modificar sus datos.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra positiva.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_update_invalid_id()`

Resuelve CU 1.1. Prueba para comprobar que un usuario no puede modificar sus datos si no se ha dado de alta previamente.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_change_user_password() throws DuplicateInstanceException, InstanceNotFoundException,    IncorrectPasswordException, IncorrectLoginException`

Resuelve CU 1.1. Prueba para comprobar que un usuario puede modificar su clave de acceso.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_update_password_with_invaled_id()`

Resuelve CU 1.1. Prueba para comprobar que un usuario no puede modificar su clave de acceso si no se ha dado de alta previamente.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_fail_when_update_password_with_incorrect_password()`

Resuelve CU 1.1. Prueba para comprobar que un usuario no puede modificar su clave de acceso si no provee la que tenía previamente.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.

## `@Test  public void should_return_list_with_clients() throws InstanceNotFoundException`

Resuelve CU 2. Prueba para comprobar que se puede obtener la lista de clientes registrados en la aplicación.

Nivel de prueba: unidad.

Categorías a las que pertenece: prueba funcional dinámica de caja negra negativa.

Mecanismo de selección de datos: prueba con generación de datos de entrada estática.