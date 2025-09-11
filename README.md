Banco de Dados:

CREATE TABLE `mysql`.`users` (
  `Id` INT NOT NULL,
  `Name` VARCHAR(45) NULL,
  `Email` VARCHAR(45) NULL,
  `UltimoAcesso` VARCHAR(45) NULL,
  PRIMARY KEY (`Id`));

SELECT * FROM mysql.users;

INSERT INTO mysql.users(id, name, email, ultimoacesso)
VALUES(1, 'Pedro', 'pedro@email.com', 'Hoje');
