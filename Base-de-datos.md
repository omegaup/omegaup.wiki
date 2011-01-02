Usuarios registrados. Toda la información debe ser opcional para el usuario que nomás quiere 'llegar y enviar solución'.

```sql
CREATE TABLE IF NOT EXISTS `Usuarios` (
  `userID` int(11) NOT NULL auto_increment,
  `username` varchar(50) NOT NULL,
  `password` char(32) default NULL,
  `email` varchar(256) default NULL,
  `nombre` varchar(256) default NULL,
  `resueltos` int(11) NOT NULL default '0',
  `intentados` int(11) NOT NULL default '0',
  `pais` varchar(64) default NULL,
  `estado` varchar(64) default NULL,
  `escuela` varchar(64) default NULL,
  `gradoestudios` varchar(64) default NULL,
  `graduacion` date default NULL,
  `fechaNacimiento` date default NULL,
  `ultimoAcceso` timestamp NOT NULL default CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP,
  PRIMARY KEY  (`userID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```

Catálogos para la normalización

```sql
CREATE TABLE IF NOT EXISTS `Paises` (
  `paisID` int(11) NOT NULL,
  `nombre` varchar(50) NOT NULL,
  PRIMARY KEY  (`paisID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

```sql
CREATE TABLE IF NOT EXISTS `Estados` (
  `estadoID` int(11) NOT NULL,
  `paisID` int(11) NOT NULL,
  `nombre` varchar(50) NOT NULL,
  PRIMARY KEY  (`estadoID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

```sql
CREATE TABLE IF NOT EXISTS `Escuelas` (
  `escuelaID` int(11) NOT NULL,
  `estadoID` int(11) NOT NULL,
  `nombre` varchar(50) NOT NULL,
  PRIMARY KEY  (`escuelaID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8
```

Tokens de autorización para los logins.
```sql
CREATE TABLE IF NOT EXISTS `AuthTokens` (
  `userID` int(11) NOT NULL,
  `authToken` varchar(256) NOT NULL,
  PRIMARY KEY  (`authToken`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

Avisos generales que aparecen en la pagina principal

```sql
CREATE TABLE IF NOT EXISTS `Avisos` (
  `avisoID` int(11) NOT NULL auto_increment COMMENT 'Identificador del aviso',
  `userID` int(11) NOT NULL COMMENT 'UserID del autor de este aviso',
  `fecha` timestamp NOT NULL default CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP COMMENT 'Fecha de creacion de este aviso',
  `aviso` text NOT NULL COMMENT 'Mensaje de texto del aviso',
  PRIMARY KEY  (`avisoID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```

Cuando alguien solicita un nuevo password, se genera un token, se guarda aqui, y se le envia por correo electronico. Si coinciden despues cuando el haga click en el link, si el token es igual a este, entonces si viene de su correo, y procederemos a cambiar al pass. **Agregue una fecha para invalidar reseteos despues de cierto tiempo.**

```sql
CREATE TABLE IF NOT EXISTS `CambioPass` (
  `userID` int(11) NOT NULL COMMENT 'Identificador de a que usuario pertenece este token',
  `token` char(64) NOT NULL COMMENT 'El token que se genera aleatoriamente para luego comparar cuando el usuario haga click en el link',
  `ip` char(15) NOT NULL COMMENT 'El ip desde donde se genero este reseteo de password',
  `expiracion` timestamp NOT NULL default CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP COMMENT 'La fecha en que vence este token',
  PRIMARY KEY  (`userID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

Sistema de mensajería dentro del sitio.

* _lhchavez: propongo cambiar esta tabla por una de clarificaciones que esté ligada a problemas y/o a concursos_

```sql
CREATE TABLE IF NOT EXISTS `Mensajes` (
  `mensajeID` int(11) NOT NULL auto_increment,
  `leido` tinyint(1) NOT NULL default '0',
  `de` int(11) NOT NULL,
  `para` int(11) NOT NULL,
  `mensaje` tinytext NOT NULL,
  `fecha` timestamp NOT NULL default CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP,
  PRIMARY KEY  (`mensajeID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```

Problemas del juez

* _lhchavez: propongo que las redacciones estén en el sistema de archivos, por cuestiones de eficiencia_

```sql
CREATE TABLE IF NOT EXISTS `Problemas` (
  `problemaID` int(11) NOT NULL auto_increment,
  `publico` tinyint(1) NOT NULL default '1',
  `autor` int(11) NOT NULL,
  `titulo` varchar(256) NOT NULL,
  `alias` varchar(10) default NULL,
  `validador` enum('remoto','literal','token','token-caseless','token-numeric') NOT NULL default 'token-numeric',
  `servidor` enum('uva','livearchive','pku','tju','spoj') default NULL,
  `id_remoto` varchar(10) default NULL,
  `tiempoLimite` int(11) default '3000',
  `memoriaLimite` int(11) default '64',
  `vistas` int(11) NOT NULL default '0',
  `envios` int(11) NOT NULL default '0',
  `aceptados` int(11) NOT NULL default '0',
  `dificultad` double NOT NULL default '0',
  PRIMARY KEY  (`problemaID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```

Concursos que se llevan a cabo en el juez. **Agregado Estado actual**
*Como funcionaria eso de 'estado actual' ? Cada persona que revise el concurso se basaria en el calculo de hora-inicio, hora-final, no ? Si esa persona se basara en el campo 'estado actual' entonces alguien externo como un crontab, o un procedimiento almacenado seria el encargado de mantener ese campo actualizado con el estado actual. Si no hubiera un factor externo como ese cada usuario tendria que calcular con los timestamps si ese concurso esta activo, y ponerlo en ese campo, y luego revisar ese campo... como que un poco redundante no ? Si de todos modos va a hacer el calculo, porque agregar ese campo de estado actual? A menos que usemos el factor externo que menciono. Haber si me explique :P*

```sql
CREATE TABLE IF NOT EXISTS `Concursos` (
  `concursoID` int(11) NOT NULL auto_increment COMMENT 'El identificador unico para cada concurso',
  `titulo` varchar(256) NOT NULL COMMENT 'El titulo que aparecera en cada concurso',
  `descripcion` tinytext NOT NULL COMMENT 'Una breve descripcion de cada concurso',
  `inicio` timestamp NOT NULL default '0000-00-00 00:00:00' COMMENT 'Hora de inicio de este concurso',
  `final` timestamp NOT NULL default '0000-00-00 00:00:00' COMMENT 'Hora de finalizacion de este concurso',
  `estilo` enum('icpc','anpa','topcoder','codejam') NOT NULL default 'icpc' COMMENT 'Estilo de este concurso. Si es repetición, debe ser el mismo que el original',
  `creador` int(11) NOT NULL COMMENT 'el userID del usuario que creo este concurso',
  `repeticionID` int(11) DEFAULT NULL COMMENT 'Este campo es para las repeticiones de algún concurso'
  PRIMARY KEY  (`concursoID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```

Relacion entre Concursos y los problemas que tiene este

```sql
CREATE TABLE IF NOT EXISTS `ProblemasConcurso` (
  `concursoID` int(11) NOT NULL,
  `problemaID` int(11) NOT NULL,
  `puntos` double NOT NULL default '1',
  PRIMARY KEY  (`concursoID`,`problemaID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

Estado de todas las ejecuciones. Hay un campo de Concurso, donde es el CID (contestID) si este run fue parte de un concurso, de no ser parte de un concurso tiene un NULL.

```sql
CREATE TABLE IF NOT EXISTS `Ejecuciones` (
  `ejecucionID` int(11) NOT NULL auto_increment,
  `usuarioID` int(11) NOT NULL,
  `problemaID` int(11) NOT NULL,
  `concursoID` int(11) default NULL,
  `guid` char(32) NOT NULL,
  `lenguaje` enum('c','cpp','java','py','rb','pl','cs') NOT NULL,
  `estado` enum('nuevo','espera','compilando','ejecutando','listo') NOT NULL default 'nuevo',
  `veredicto` enum('AC','WA','PE','RTE','MLE','TLE','RFE','JE') NOT NULL,
  `tiempo` int(11) NOT NULL default '0',
  `memoria` int(11) NOT NULL default '0',
  `puntuacion` double NOT NULL default '0',
  `ip` char(15) NOT NULL,
  `fecha` timestamp NOT NULL default CURRENT_TIMESTAMP,
  PRIMARY KEY  (`ejecucionID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```