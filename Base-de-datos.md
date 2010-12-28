Usuarios registrados. Toda la información debe ser opcional para el usuario que nomás quiere 'llegar y enviar solución'.

```sql
    CREATE TABLE Usuarios (
        userID INT NOT NULL AUTO_INCREMENT,
        username VARCHAR(50) NOT NULL,
        password CHAR(32) NULL, -- a partir de aquí, todo es opcional
        email VARCHAR(256) NULL,
        nombre VARCHAR(256) NULL,
        resueltos INT NOT NULL DEFAULT 0,
        intentados INT NOT NULL DEFAULT 0,
        pais VARCHAR(64) NULL,
        estado VARCHAR(64) NULL,
        escuela VARCHAR(64) NULL,
        gradoestudios VARCHAR(64) NULL,
        graduacion DATE NULL,
        fecha_nacimiento DATE NULL,
        ultimo_acceso TIMESTAMP NOT NULL
    );
```

Catálogos para la normalización

```sql
    CREATE TABLE Paises (
        paisID INT NOT NULL AUTO_INCREMENT,
        nombre VARCHAR(50) NOT NULL
    );
```

```sql
    CREATE TABLE Estados (
        estadoID INT NOT NULL AUTO_INCREMENT,
        paisID INT NOT NULL,
        nombre VARCHAR(50) NOT NULL
    );
```

```sql
    CREATE TABLE Escuelas (
        escuelaID INT NOT NULL AUTO_INCREMENT,
        estadoID INT NOT NULL,
        nombre VARCHAR(50) NOT NULL
    );
```

Tokens de autorización para los logins. **Falta ver bien eso del OAuth para saber exactamente qué información necesitamos persistir**
```sql
    CREATE TABLE Auth_Tokens (
        userID INT NOT NULL,
        email VARCHAR(256) NOT NULL,
        auth_token VARCHAR(256) NOT NULL
    );
```

Avisos generales que aparecen en la pagina principal

```sql
    CREATE TABLE Avisos (
        avisoID INT NOT NULL AUTO_INCREMENT,
        fecha TIMESTAMP NOT NULL,
        aviso TEXT NOT NULL
    );
```

Cuando alguien solicita un nuevo password, se genera un token, se guarda aqui, y se le envia por correo electronico. Si coinciden despues cuando el haga click en el link, si el token es igual a este, entonces si viene de su correo, y procederemos a cambiar al pass. **Agregue una fecha para invalidar reseteos despues de cierto tiempo.**

```sql
    CREATE TABLE CambioPass (
        userID INT NOT NULL,
        token CHAR(64) NOT NULL,
        ip CHAR(15) NOT NULL,
        expiracion TIMESTAMP NOT NULL
    );
```

Sistema de mensajería dentro del sitio.

* _lhchavez: propongo cambiar esta tabla por una de clarificaciones que esté ligada a problemas y/o a concursos_

```sql
    CREATE TABLE Mensajes (
        mensajeID INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
        leido TINYINT(1) NOT NULL DEFAULT 0,
        de INT NOT NULL,
        para INT NOT NULL,
        mensaje TINYTEXT NOT NULL,
        fecha TIMESTAMP NOT NULL
    );
```

Problemas del juez

* _lhchavez: propongo que las redacciones estén en el sistema de archivos, por cuestiones de eficiencia_

```sql
    CREATE TABLE Problemas (
        problemaID INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
        publico TINYINT(1) NOT NULL DEFAULT 1,
        autor INT NOT NULL,
        titulo VARCHAR(256) NOT NULL,
        alias VARCHAR(10) NULL, -- para ya no tener que referirnos a los problemas por un número. si spoj puede, por qué nosotros no? :P
        validador ENUM('remoto', 'literal', 'token', 'token-caseless', 'token-numeric') NOT NULL DEFAULT 'token-numeric',
        servidor ENUM('uva', 'livearchive', 'pku', 'tju', 'spoj') NULL,
        id_remoto VARCHAR(10) NULL,
        -- redaccion TEXT,
        tiempo_limite INT NULL DEFAULT 3000, -- milisegundos
        memoria_limite INT NULL DEFAULT 64, -- megabytes
        vistas INT NOT NULL DEFAULT 0,
        envios INT NOT NULL DEFAULT 0,
        aceptados INT NOT NULL DEFAULT 0,
        dificultad DOUBLE NOT NULL DEFAULT 0
    );
```

Concursos que se llevan a cabo en el juez. **Agregado Estado actual**

```sql
    CREATE TABLE Concursos (
        concursoID INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
        titulo VARCHAR(256) NOT NULL,
        descripcion TINYTEXT NOT NULL,
        estado ENUM('foo') NOT NULL DEFAULT 'foo', -- pongan las opciones apropiadas :P
        inicio TIMESTAMP NOT NULL, -- ruego encarecidamente que esto esté en UTC y no en horario local
        final TIMESTAMP NOT NULL,
        estilo enum('icpc', 'anpa', 'topcoder', 'codejam') NOT NULL default 'icpc',
        creador INT NOT NULL
    );
```

Relacion entre Concursos y los problemas que tiene este

```sql
    CREATE TABLE ProblemasConcurso (
        concursoID INT NOT NULL,
        problemaID INT NOT NULL,
        puntos DOUBLE NOT NULL DEFAULT 1
    );
```

Estado de todas las ejecuciones. Hay un campo de Concurso, donde es el CID (contestID) si este run fue parte de un concurso, de no ser parte de un concurso tiene un NULL.

```sql
    CREATE TABLE Ejecuciones (
        ejecucionID INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
        usuarioID INT NOT NULL,
        problemaID INT NOT NULL,
        concursoID INT NULL,
        guid CHAR(32) NOT NULL, -- para no guardar los runs y su información como 15.cpp en el sistema de archivos :P
        lenguaje ENUM('c', 'cpp', 'java', 'py', 'rb', 'pl', 'cs') NOT NULL,
        estado ENUM('nuevo', 'espera', 'compilando', 'ejecutando', 'listo') NOT NULL DEFAULT 'nuevo',
        veredicto ENUM('AC', 'WA', 'PE', 'RTE', 'MLE', 'TLE', 'RFE', 'JE') NOT NULL,
        tiempo INT NOT NULL DEFAULT 0, -- milisegundos
        memoria INT NOT NULL DEFAULT 0, -- memoria
        puntuacion DOUBLE NOT NULL DEFAULT 0,
        ip CHAR(15) NOT NULL,
        fecha TIMESTAMP NOT NULL
    );
```