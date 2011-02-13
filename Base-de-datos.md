# Base de datos
##Revisión 7

##Changelist
* Se agregó un status nuevo a los veredictos (Partial Accepted)
* Agregando un campo para almacenar la puntuación de una ejecución en un concurso (para poder distinguir entre problemas resueltos, sin importar el concurso).
* Agregando foreing keys a todo el mundo ftw.

* Problemas:
  * Autor ahora se relaciona a un userID.
  * Nueva columna: 'fechaDeCreacion' Guarda la fecha cuando se crea un problema para alimentar la consulta de 'agregados recientemente'
  * Se agregó campo 'fuente' para que el usuario escriba de dónde sacó el problema si no es suyo.

* Concursos:
  * Columna 'abierto' agregada, default: true

* **Nuevas tablas:**
  * Coder del mes
    * Nueva tabla para históricos del coder del mes :)

  * ConcursantesConcurso
    * Si un concurso es cerrado, esta será la tabla de donde se obtendrán los concursantes que pueden participar en tal concurso.

  * Favoritos
    * Si un usuario marca como favorito un problema, se crea un registro en esta tabla

  * Tags y ProblemasTags
    * Tablas para taggear problemas

  * Idiomas e IdiomasProblema   
    * Se guardará un registro en la tabla IdiomasProblema por cada traducción del problema (incluyendo la default).

  * Clarificaciones
    * Se guardan las clarificaciones, con un campo (Publicacble) que indica si la clarificación se publica a la banda en general o sólo le aparece al concursante que la creó.


```sql
SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='TRADITIONAL';

CREATE SCHEMA IF NOT EXISTS `openjuan` DEFAULT CHARACTER SET utf8 ;
USE `openjuan` ;

-- -----------------------------------------------------
-- Table `openjuan`.`Paises`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Paises` (
  `paisID` INT(11) NOT NULL ,
  `nombre` VARCHAR(50) NOT NULL ,
  PRIMARY KEY (`paisID`) )
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Catálogos para la normalización';


-- -----------------------------------------------------
-- Table `openjuan`.`Estados`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Estados` (
  `estadoID` INT(11) NOT NULL ,
  `paisID` INT(11) NOT NULL ,
  `nombre` VARCHAR(50) NOT NULL ,
  PRIMARY KEY (`estadoID`) ,
  INDEX `paisID` (`paisID` ASC) ,
  CONSTRAINT `paisID`
    FOREIGN KEY (`paisID` )
    REFERENCES `openjuan`.`Paises` (`paisID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Catálogos para la normalización';


-- -----------------------------------------------------
-- Table `openjuan`.`Escuelas`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Escuelas` (
  `escuelaID` INT(11) NOT NULL ,
  `estadoID` INT(11) NOT NULL ,
  `nombre` VARCHAR(50) NOT NULL ,
  PRIMARY KEY (`escuelaID`) ,
  INDEX `estadoID` (`estadoID` ASC) ,
  CONSTRAINT `estadoID`
    FOREIGN KEY (`estadoID` )
    REFERENCES `openjuan`.`Estados` (`estadoID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Catálogos para la normalización';


-- -----------------------------------------------------
-- Table `openjuan`.`Usuarios`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Usuarios` (
  `userID` INT(11) NOT NULL AUTO_INCREMENT ,
  `username` VARCHAR(50) NOT NULL ,
  `password` CHAR(32) NULL DEFAULT NULL ,
  `email` VARCHAR(256) NULL DEFAULT NULL ,
  `nombre` VARCHAR(256) NULL DEFAULT NULL ,
  `resueltos` INT(11) NOT NULL DEFAULT '0' ,
  `intentados` INT(11) NOT NULL DEFAULT '0' ,
  `paisID` INT(11) NULL DEFAULT NULL ,
  `estadoID` INT(11) NULL DEFAULT NULL ,
  `escuelaID` INT(11) NULL DEFAULT NULL ,
  `gradoestudios` VARCHAR(64) NULL DEFAULT NULL ,
  `graduacion` DATE NULL DEFAULT NULL ,
  `fechaNacimiento` DATE NULL DEFAULT NULL ,
  `ultimoAcceso` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP ,
  PRIMARY KEY (`userID`) ,
  INDEX `paisID` (`paisID` ASC) ,
  INDEX `estadoID` (`estadoID` ASC) ,
  INDEX `escuelaID` (`escuelaID` ASC) ,
  CONSTRAINT `paisID`
    FOREIGN KEY (`paisID` )
    REFERENCES `openjuan`.`Paises` (`paisID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `estadoID`
    FOREIGN KEY (`estadoID` )
    REFERENCES `openjuan`.`Estados` (`estadoID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `escuelaID`
    FOREIGN KEY (`escuelaID` )
    REFERENCES `openjuan`.`Escuelas` (`escuelaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
AUTO_INCREMENT = 1
DEFAULT CHARACTER SET = utf8
COMMENT = 'Usuarios registrados. Toda la información debe ser opcional para el usuario que nomás quiere \'llegar y enviar solución\'.';


-- -----------------------------------------------------
-- Table `openjuan`.`AuthTokens`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`AuthTokens` (
  `userID` INT(11) NOT NULL ,
  `authToken` VARCHAR(256) NOT NULL ,
  PRIMARY KEY (`authToken`) ,
  INDEX `userID` (`userID` ASC) ,
  CONSTRAINT `userID`
    FOREIGN KEY (`userID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Tokens de autorización para los logins.';


-- -----------------------------------------------------
-- Table `openjuan`.`Avisos`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Avisos` (
  `avisoID` INT(11) NOT NULL AUTO_INCREMENT COMMENT 'Identificador del aviso' ,
  `userID` INT(11) NOT NULL COMMENT 'UserID del autor de este aviso' ,
  `fecha` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP COMMENT 'Fecha de creacion de este aviso' ,
  `aviso` TEXT NOT NULL COMMENT 'Mensaje de texto del aviso' ,
  PRIMARY KEY (`avisoID`) ,
  INDEX `userID` (`userID` ASC) ,
  CONSTRAINT `userID`
    FOREIGN KEY (`userID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
AUTO_INCREMENT = 1
DEFAULT CHARACTER SET = utf8
COMMENT = 'Sistema de mensajería dentro del sitio. Queda pendiente clarificaciones.';


-- -----------------------------------------------------
-- Table `openjuan`.`CambioPass`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`CambioPass` (
  `userID` INT(11) NOT NULL COMMENT 'Identificador de a que usuario pertenece este token' ,
  `token` CHAR(64) NOT NULL COMMENT 'El token que se genera aleatoriamente para luego comparar cuando el usuario haga click en el link' ,
  `ip` CHAR(15) NOT NULL COMMENT 'El ip desde donde se genero este reseteo de password' ,
  `expiracion` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP COMMENT 'La fecha en que vence este token' ,
  PRIMARY KEY (`userID`) ,
  INDEX `userID` (`userID` ASC) ,
  CONSTRAINT `userID`
    FOREIGN KEY (`userID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Cuando alguien solicita un nuevo password, se genera un token, se guarda aqui, y se le envia por correo electronico. Si coinciden despues cuando el haga click en el link, si el token es igual a este, entonces si viene de su correo, y procederemos a cambiar al pass. Agregue una fecha para invalidar reseteos despues de cierto tiempo.';


-- -----------------------------------------------------
-- Table `openjuan`.`Mensajes`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Mensajes` (
  `mensajeID` INT(11) NOT NULL AUTO_INCREMENT ,
  `leido` TINYINT(1) NOT NULL DEFAULT '0' ,
  `deID` INT(11) NOT NULL ,
  `paraID` INT(11) NOT NULL ,
  `mensaje` TINYTEXT NOT NULL ,
  `fecha` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP on update CURRENT_TIMESTAMP ,
  PRIMARY KEY (`mensajeID`) ,
  INDEX `deID` (`deID` ASC, `paraID` ASC) ,
  CONSTRAINT `deID`
    FOREIGN KEY (`deID` , `paraID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` , `userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
AUTO_INCREMENT = 1
DEFAULT CHARACTER SET = utf8
COMMENT = 'Sistema de mensajería dentro del sitio.';


-- -----------------------------------------------------
-- Table `openjuan`.`Problemas`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Problemas` (
  `problemaID` INT(11) NOT NULL AUTO_INCREMENT ,
  `publico` TINYINT(1) NOT NULL DEFAULT '1' ,
  `autorID` INT(11) NOT NULL ,
  `titulo` VARCHAR(256) NOT NULL ,
  `alias` VARCHAR(10) NULL DEFAULT NULL ,
  `validador` ENUM('remoto','literal','token','token-caseless','token-numeric') NOT NULL DEFAULT 'token-numeric' ,
  `servidor` ENUM('uva','livearchive','pku','tju','spoj') NULL DEFAULT NULL ,
  `id_remoto` VARCHAR(10) NULL DEFAULT NULL ,
  `tiempoLimite` INT(11) NULL DEFAULT '3000' ,
  `memoriaLimite` INT(11) NULL DEFAULT '64' ,
  `vistas` INT(11) NOT NULL DEFAULT '0' ,
  `envios` INT(11) NOT NULL DEFAULT '0' ,
  `aceptados` INT(11) NOT NULL DEFAULT '0' ,
  `dificultad` DOUBLE NOT NULL DEFAULT '0' ,
  `fechaDeCreacion` DATETIME NOT NULL DEFAULT 0000-00-00 00:00 COMMENT 'Guarda la fecha cuando se creó un problema para alimentar la consulta de \'agregados recientemente\'' ,
  `fuente` VARCHAR(256) NULL COMMENT 'Campo para que el creador escriba de dónde sacó el problema (si no es suyo totalmente).' ,
  PRIMARY KEY (`problemaID`) ,
  INDEX `autorID` (`autorID` ASC) ,
  CONSTRAINT `autorID`
    FOREIGN KEY (`autorID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
AUTO_INCREMENT = 1
DEFAULT CHARACTER SET = utf8
COMMENT = 'Se creará un registro por cada problema que se importe de un juez externo, para beneficiar la estabilidad de las foreign keys en ProblemasConcurso; en el campo \'servidor\' se guardará la referencia para obtener la redacción.';


-- -----------------------------------------------------
-- Table `openjuan`.`Concursos`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Concursos` (
  `concursoID` INT(11) NOT NULL AUTO_INCREMENT COMMENT 'El identificador unico para cada concurso' ,
  `titulo` VARCHAR(256) NOT NULL COMMENT 'El titulo que aparecera en cada concurso' ,
  `descripcion` TINYTEXT NOT NULL COMMENT 'Una breve descripcion de cada concurso.' ,
  `inicio` TIMESTAMP NOT NULL DEFAULT 0000-00-00 00:00:00 COMMENT 'Hora de inicio de este concurso' ,
  `final` TIMESTAMP NOT NULL DEFAULT 0000-00-00 00:00:00 COMMENT 'Hora de finalizacion de este concurso' ,
  `estilo` ENUM('icpc','anpa','topcoder','codejam') NOT NULL DEFAULT icpc COMMENT 'Estilo de este concurso. Si es repetición, debe ser el mismo que el original' ,
  `creadorID` INT(11) NOT NULL COMMENT 'el userID del usuario que creo este concurso' ,
  `repeticionID` INT(11) NOT NULL COMMENT 'Este campo es para las repeticiones de algún concurso' ,
  `abierto` TINYINT(1)  NOT NULL DEFAULT TRUE COMMENT 'False implica concurso cerrado, ver la tabla ConcursantesConcurso' ,
  PRIMARY KEY (`concursoID`) ,
  INDEX `creadorID` (`creadorID` ASC) ,
  INDEX `repeticionID` (`concursoID` ASC) ,
  CONSTRAINT `creadorID`
    FOREIGN KEY (`creadorID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `repeticionID`
    FOREIGN KEY (`concursoID` )
    REFERENCES `openjuan`.`Concursos` (`concursoID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Concursos que se llevan a cabo en el juez.';


-- -----------------------------------------------------
-- Table `openjuan`.`ProblemasConcurso`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`ProblemasConcurso` (
  `concursoID` INT(11) NOT NULL ,
  `problemaID` INT(11) NOT NULL ,
  `puntos` DOUBLE NOT NULL DEFAULT '1' ,
  PRIMARY KEY (`concursoID`, `problemaID`) ,
  INDEX `concursoID` (`concursoID` ASC) ,
  INDEX `problemaID` (`problemaID` ASC) ,
  CONSTRAINT `concursoID`
    FOREIGN KEY (`concursoID` )
    REFERENCES `openjuan`.`Concursos` (`concursoID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `problemaID`
    FOREIGN KEY (`problemaID` )
    REFERENCES `openjuan`.`Problemas` (`problemaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Relacion entre Concursos y los problemas que tiene este';


-- -----------------------------------------------------
-- Table `openjuan`.`Ejecuciones`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Ejecuciones` (
  `ejecucionID` INT(11) NOT NULL AUTO_INCREMENT ,
  `usuarioID` INT(11) NOT NULL ,
  `problemaID` INT(11) NOT NULL ,
  `concursoID` INT(11) NULL DEFAULT NULL ,
  `guid` CHAR(32) NOT NULL ,
  `lenguaje` ENUM('c','cpp','java','py','rb','pl','cs','p') NOT NULL ,
  `estado` ENUM('nuevo','espera','compilando','ejecutando','listo') NOT NULL DEFAULT 'nuevo' ,
  `veredicto` ENUM('AC','PA','PE','WA','TLE','OLE','MLE','RTE','RFE','CE','JE') NOT NULL ,
  `tiempo` INT(11) NOT NULL DEFAULT '0' ,
  `memoria` INT(11) NOT NULL DEFAULT '0' ,
  `puntuacion` DOUBLE NOT NULL DEFAULT '0' , -- proporción (entre 0 y 1) de los casos resueltos correctamente
  `puntuacion_concurso` DOUBLE NOT NULL DEFAULT '0' , -- puntuación ajustada según las reglas del concurso
  `ip` CHAR(15) NOT NULL ,
  `fecha` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ,
  PRIMARY KEY (`ejecucionID`) ,
  INDEX `usuarioID` (`usuarioID` ASC) ,
  INDEX `problemaID` (`problemaID` ASC) ,
  INDEX `concursoID` () ,
  CONSTRAINT `usuarioID`
    FOREIGN KEY (`usuarioID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `problemaID`
    FOREIGN KEY (`problemaID` )
    REFERENCES `openjuan`.`Problemas` (`problemaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
AUTO_INCREMENT = 1
DEFAULT CHARACTER SET = utf8
COMMENT = 'Estado de todas las ejecuciones. Hay un campo de Concurso, donde es el CID (contestID) si este run fue parte de un concurso, de no ser parte de un concurso tiene un NULL.';


-- -----------------------------------------------------
-- Table `openjuan`.`CoderDelMes`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`CoderDelMes` (
  `coderID` INT(11) NOT NULL AUTO_INCREMENT ,
  `descripcion` TINYTEXT NULL ,
  `fecha` DATE NOT NULL DEFAULT 1000-01-01 COMMENT 'Fecha no es UNIQUE por si hay más de 1 coder de mes.' ,
  `entrevistaURL` VARCHAR(256) NULL COMMENT 'Para linekar a un post del blog con entrevistas.' ,
  PRIMARY KEY (`coderID`) ,
  INDEX `coderDelMesID` (`coderID` ASC) ,
  CONSTRAINT `coderDelMesID`
    FOREIGN KEY (`coderID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Guardar histórico de coders del mes de forma sencilla.';


-- -----------------------------------------------------
-- Table `openjuan`.`ConcursanteConcursos`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`ConcursanteConcursos` (
  `userID` INT(11) NOT NULL ,
  `concursoID` INT(11) NOT NULL ,
  PRIMARY KEY (`userID`, `concursoID`) ,
  INDEX `userID` (`userID` ASC) ,
  INDEX `concursoID` (`concursoID` ASC) ,
  CONSTRAINT `userID`
    FOREIGN KEY (`userID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `concursoID`
    FOREIGN KEY (`concursoID` )
    REFERENCES `openjuan`.`Concursos` (`concursoID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Si un concurso es cerrado, esta será la tabla de donde se obtendrán los concursantes que pueden participar en tal concurso.';


-- -----------------------------------------------------
-- Table `openjuan`.`Favoritos`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Favoritos` (
  `userID` INT(11) NOT NULL ,
  `problemaID` INT(11) NOT NULL ,
  PRIMARY KEY (`userID`, `problemaID`) ,
  INDEX `userID` (`userID` ASC) ,
  INDEX `problemaID` (`problemaID` ASC) ,
  CONSTRAINT `userID`
    FOREIGN KEY (`userID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `problemaID`
    FOREIGN KEY (`problemaID` )
    REFERENCES `openjuan`.`Problemas` (`problemaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Si un usuario marca como favorito un problema, se crea un registro en esta tabla.';


-- -----------------------------------------------------
-- Table `openjuan`.`Tags`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Tags` (
  `tagID` INT(11) NOT NULL AUTO_INCREMENT ,
  `nombre` VARCHAR(45) NOT NULL ,
  `descripcion` TINYTEXT NULL ,
  PRIMARY KEY (`tagID`) )
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Guarda los tags para los problemas';


-- -----------------------------------------------------
-- Table `openjuan`.`TagsProblemas`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`TagsProblemas` (
  `problemaID` INT(11) NOT NULL ,
  `tagID` INT(11) NOT NULL ,
  PRIMARY KEY (`problemaID`, `tagID`) ,
  INDEX `tagID` (`tagID` ASC) ,
  INDEX `problemaID` (`problemaID` ASC) ,
  CONSTRAINT `tagID`
    FOREIGN KEY (`tagID` )
    REFERENCES `openjuan`.`Tags` (`tagID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `problemaID`
    FOREIGN KEY (`problemaID` )
    REFERENCES `openjuan`.`Problemas` (`problemaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Guarda la relacion entre Problemas y sus Tags';


-- -----------------------------------------------------
-- Table `openjuan`.`Idiomas`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Idiomas` (
  `idiomaID` INT(11) NOT NULL AUTO_INCREMENT ,
  `nombre` VARCHAR(45) NOT NULL ,
  `paisID` INT(11) NULL COMMENT 'Se guarda la relación con el país para defaultear más rápido.' ,
  PRIMARY KEY (`idiomaID`) ,
  UNIQUE INDEX `nombre_UNIQUE` (`nombre` ASC) ,
  INDEX `paisID` (`paisID` ASC) ,
  CONSTRAINT `paisID`
    FOREIGN KEY (`paisID` )
    REFERENCES `openjuan`.`Paises` (`paisID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Lista de idiomas que potencialmente se soportarían.';


-- -----------------------------------------------------
-- Table `openjuan`.`ProblemasIdiomas`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`ProblemasIdiomas` (
  `problemaID` INT(11) NOT NULL ,
  `idiomaID` INT(11) NOT NULL ,
  `traductorID` INT(11) NOT NULL ,
  PRIMARY KEY (`problemaID`, `idiomaID`) ,
  INDEX `problemaID` (`problemaID` ASC) ,
  INDEX `idiomaID` (`idiomaID` ASC) ,
  INDEX `traductorID` (`traductorID` ASC) ,
  CONSTRAINT `problemaID`
    FOREIGN KEY (`problemaID` )
    REFERENCES `openjuan`.`Problemas` (`problemaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `idiomaID`
    FOREIGN KEY (`idiomaID` )
    REFERENCES `openjuan`.`Idiomas` (`idiomaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `traductorID`
    FOREIGN KEY (`traductorID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Se crea un registro aquí por cada idioma que tenga el problema. Las traducciones viven en el filesystem y no en la bdd.';


-- -----------------------------------------------------
-- Table `openjuan`.`Clarificaciones`
-- -----------------------------------------------------
CREATE  TABLE IF NOT EXISTS `openjuan`.`Clarificaciones` (
  `clarificacionID` INT(11) NOT NULL AUTO_INCREMENT ,
  `autorID` INT(11) NOT NULL COMMENT 'Autor de la clarificación.' ,
  `mensaje` TEXT NOT NULL ,
  `respuesta` TEXT NOT NULL ,
  `fecha` TIMESTAMP NOT NULL DEFAULT 0000-00-00 00:00 ,
  `problemaID` INT(11) NOT NULL COMMENT 'Lo ideal es que la clarificacion le llegue al problemsetter que escribio el problema.' ,
  `concursoID` INT(11) NULL COMMENT 'Puede ser nulo si la clarificacion no se da en un concurso.' ,
  `publicable` TINYINT(1)  NOT NULL DEFAULT FALSE COMMENT 'Sólo las clarificaciones que el problemsetter marque como publicacbles apareceran en la lista que toda la banda puede ver. Sino, solo al usuario. ' ,
  PRIMARY KEY (`clarificacionID`) ,
  INDEX `problemaID` (`problemaID` ASC) ,
  INDEX `concursoID` (`concursoID` ASC) ,
  INDEX `autorID` (`autorID` ASC) ,
  CONSTRAINT `problemaID`
    FOREIGN KEY (`problemaID` )
    REFERENCES `openjuan`.`Problemas` (`problemaID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `concursoID`
    FOREIGN KEY (`concursoID` )
    REFERENCES `openjuan`.`Concursos` (`concursoID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `autorID`
    FOREIGN KEY (`autorID` )
    REFERENCES `openjuan`.`Usuarios` (`userID` )
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = MyISAM
DEFAULT CHARACTER SET = utf8
COMMENT = 'Se guardan las clarificaciones, con un campo (Publicacble) que indica si la clarificación se publica a la banda en general o sólo le aparece al concursante que la creó.';



SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

```