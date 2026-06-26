# sql
-- CREAR DATABASE
CREATE DATABASE PATAFINDER_GRUPO5;
GO
USE PATAFINDER_GRUPO5;

-- ===================
-- CREAR TABLAS DEL TP
-- ===================

CREATE TABLE VETERINARIA (
    ID_VETERINARIA INT IDENTITY(1,1) PRIMARY KEY,
    NOMBRE_VETERINARIA VARCHAR(50) NOT NULL,
    ESTADO_VETERINARIA CHAR(1) DEFAULT 'A',
    MAIL VARCHAR(50) UNIQUE NOT NULL,

    CONSTRAINT CHK_NOMBRE_VET
        CHECK (NOMBRE_VETERINARIA NOT LIKE '%[0-9]%'),

    CONSTRAINT CHK_ESTADO_VET
        CHECK (ESTADO_VETERINARIA IN ('A', 'B')),

    CONSTRAINT CHK_CORREO_VET
        CHECK (
            MAIL LIKE '[A-Za-z0-9.%+-]%@[A-Za-z0-9.-]%.[A-Za-z]%'
            AND MAIL NOT LIKE '% %'
        )
);

CREATE TABLE SUCURSAL (
    ID_SUCURSAL INT IDENTITY(1,1) PRIMARY KEY,
    NOMBRE_SUCURSAL VARCHAR(50) NOT NULL,
    ESTADO_SUCURSAL CHAR(1) DEFAULT 'A',
    ID_VETERINARIA INT NULL,

    CONSTRAINT CHK_NOMBRE_SUC
        CHECK (NOMBRE_SUCURSAL NOT LIKE '%[0-9]%'),

    CONSTRAINT CHK_ESTADO_SUC
        CHECK (ESTADO_SUCURSAL IN ('A', 'B')),

    FOREIGN KEY (ID_VETERINARIA)
        REFERENCES VETERINARIA(ID_VETERINARIA)
);

CREATE TABLE CALENDARIO_GUARDIA (
    ID_GUARDIA INT IDENTITY(1,1) PRIMARY KEY,
    DIA_SEMANA VARCHAR(20) NOT NULL,
    ES_24_HS VARCHAR(2) DEFAULT 'NO',
    ID_SUCURSAL INT NOT NULL,

    CONSTRAINT CHK_DIA_SEMANA 
    CHECK(DIA_SEMANA IN 
    ('Lunes','Martes','Miercoles','Jueves','Viernes','Sabado','Domingo')),

    CONSTRAINT CHK_ES_24_HS 
    CHECK(ES_24_HS IN ('SI','NO')),

    CONSTRAINT UQ_CALENDARIO_GUARDIA_SUCURSAL_DIA
    UNIQUE (ID_SUCURSAL, DIA_SEMANA),

    FOREIGN KEY (ID_SUCURSAL)
    REFERENCES SUCURSAL(ID_SUCURSAL)
);

CREATE TABLE TELEFONO_SUCURSAL(
ID_TELEFONO INT IDENTITY(1,1) PRIMARY KEY,
NUMERO_TELEFONO VARCHAR(20) NOT NULL,
ID_SUCURSAL INT NOT NULL,
TIPO_TELEFONO VARCHAR(20) NOT NULL,

FOREIGN KEY (ID_SUCURSAL) REFERENCES SUCURSAL(ID_SUCURSAL),
CONSTRAINT CHK_TELEFONO CHECK(NUMERO_TELEFONO NOT LIKE '%[^0-9]%'),
CONSTRAINT CHK_TIPO_TELEFONO CHECK(TIPO_TELEFONO IN ('Fijo','Celular'))
)

CREATE TABLE HORARIO (
    ID_HORARIO INT IDENTITY(1,1) PRIMARY KEY,
    HORARIO_APERTURA TIME NOT NULL,
    HORARIO_CIERRE TIME NOT NULL,
    ID_SUCURSAL INT NOT NULL,

    CONSTRAINT CHK_HORARIO 
    CHECK(HORARIO_CIERRE > HORARIO_APERTURA),

    FOREIGN KEY (ID_SUCURSAL)
    REFERENCES SUCURSAL(ID_SUCURSAL)
);

CREATE TABLE DIA_LABORABLE (
    ID_DIA INT IDENTITY(1,1) PRIMARY KEY,
    DIA_SEMANA VARCHAR(15) NOT NULL,
    ID_HORARIO INT NOT NULL,

    CONSTRAINT CHK_DIA 
    CHECK(DIA_SEMANA IN 
    ('Lunes','Martes','Miercoles','Jueves','Viernes','Sabado','Domingo')),

    FOREIGN KEY (ID_HORARIO)
    REFERENCES HORARIO(ID_HORARIO)
);
CREATE TABLE ESPECIALIDAD (
    ID_ESPECIALIDAD INT IDENTITY(1,1) PRIMARY KEY,
    NOMBRE VARCHAR(50) NOT NULL,
    DESCRIPCION VARCHAR(255) NOT NULL,
    CONSTRAINT CHK_NOMBRE_ESP 
    CHECK(NOMBRE NOT LIKE '%[0-9]%')
);

CREATE TABLE SUCURSAL_ESPECIALIDAD (
    ID_SUCURSAL INT NOT NULL,
    ID_ESPECIALIDAD INT NOT NULL,

    PRIMARY KEY (ID_SUCURSAL, ID_ESPECIALIDAD),

    FOREIGN KEY (ID_SUCURSAL)
    REFERENCES SUCURSAL(ID_SUCURSAL),

    FOREIGN KEY (ID_ESPECIALIDAD)
    REFERENCES ESPECIALIDAD(ID_ESPECIALIDAD)
); 

CREATE TABLE CODIGO_POSTAL (
    NUMERO_CODIGO_POSTAL INT NOT NULL,
    BARRIO VARCHAR(100) NOT NULL,
    CONSTRAINT PK_Codigo_Postal PRIMARY KEY (NUMERO_CODIGO_POSTAL)
);
 
CREATE TABLE DIRECCION (
    ID_SUCURSAL INT NOT NULL,
    CALLE VARCHAR(100) NOT NULL,
    ALTURA INT NOT NULL,
    LONGITUD DECIMAL(9,6) NULL,
    LATITUD DECIMAL(9,6) NULL,
    ID_CODIGO_POSTAL INT NOT NULL,


    CONSTRAINT CHK_ALTURA CHECK (ALTURA > 0),
    CONSTRAINT CHK_LATITUD_NEGATIVA CHECK (LATITUD < 0),
    CONSTRAINT CHK_LONGITUD_NEGATIVA CHECK (LONGITUD < 0),

    CONSTRAINT PK_Direccion PRIMARY KEY (ID_SUCURSAL),
    CONSTRAINT FK_Direccion_Sucursal FOREIGN KEY (ID_SUCURSAL) 
        REFERENCES SUCURSAL(ID_SUCURSAL),
        
    CONSTRAINT FK_Direccion_Codigo_Postal FOREIGN KEY (ID_CODIGO_POSTAL) 
        REFERENCES CODIGO_POSTAL(NUMERO_CODIGO_POSTAL) 
);
-- ============================
-- INSERTAR DATOS EN LAS TABLAS
-- ============================

-- 1) VETERINARIA
INSERT INTO VETERINARIA (NOMBRE_VETERINARIA, ESTADO_VETERINARIA, MAIL) VALUES
('Patitas Felices', 'A', 'contacto.patitasfelices1@vetcaba.com.ar'),
('San Roque', 'A', 'contacto.sanroque2@vetcaba.com.ar'),
('Vida Animal', 'B', 'contacto.vidaanimal3@vetcaba.com.ar'),
('Huellas', 'A', 'contacto.huellas4@vetcaba.com.ar'),
('El Arca', 'A', 'contacto.elarca5@vetcaba.com.ar'),
('Mascotas Sanas', 'A', 'contacto.mascotassanas6@vetcaba.com.ar'),
('Animalia', 'A', 'contacto.animalia7@vetcaba.com.ar'),
('San Francisco de Asis', 'A', 'contacto.sanfranciscodeasis8@vetcaba.com.ar'),
('Pets Care', 'B', 'contacto.petscare9@vetcaba.com.ar'),
('Cuatro Patas', 'A', 'contacto.cuatropatas10@vetcaba.com.ar'),
('El Refugio', 'A', 'contacto.elrefugio11@vetcaba.com.ar'),
('Bienestar Animal', 'A', 'contacto.bienestaranimal12@vetcaba.com.ar'),
('San Martin Veterinaria', 'A', 'contacto.sanmartinveterinaria13@vetcaba.com.ar'),
('Nuevo Hogar', 'A', 'contacto.nuevohogar14@vetcaba.com.ar'),
('Vetcenter', 'A', 'contacto.vetcenter15@vetcaba.com.ar'),
('Amigos Fieles', 'A', 'contacto.amigosfieles16@vetcaba.com.ar'),
('Patas Unidas', 'B', 'contacto.patasunidas17@vetcaba.com.ar'),
('La Veterinaria del Barrio', 'A', 'contacto.laveterinariadelbarrio18@vetcaba.com.ar'),
('Centro Veterinario Norte', 'B', 'contacto.centroveterinarionorte19@vetcaba.com.ar'),
('Centro Veterinario Sur', 'B', 'contacto.centroveterinariosur20@vetcaba.com.ar'),
('Clinica Animal Plus', 'A', 'contacto.clinicaanimalplus21@vetcaba.com.ar'),
('Veterinaria Belgrano', 'A', 'contacto.veterinariabelgrano22@vetcaba.com.ar'),
('Veterinaria Palermo', 'B', 'contacto.veterinariapalermo23@vetcaba.com.ar'),
('Veterinaria Caballito', 'B', 'contacto.veterinariacaballito24@vetcaba.com.ar'),
('Veterinaria Flores', 'B', 'contacto.veterinariaflores25@vetcaba.com.ar'),
('Veterinaria Recoleta', 'A', 'contacto.veterinariarecoleta26@vetcaba.com.ar'),
('Veterinaria Boedo', 'A', 'contacto.veterinariaboedo27@vetcaba.com.ar'),
('Veterinaria Devoto', 'B', 'contacto.veterinariadevoto28@vetcaba.com.ar'),
('Veterinaria Nunez', 'A', 'contacto.veterinarianunez29@vetcaba.com.ar'),
('Veterinaria Liniers', 'A', 'contacto.veterinarialiniers30@vetcaba.com.ar'),
('Pet Life', 'B', 'contacto.petlife31@vetcaba.com.ar'),
('Animal House', 'A', 'contacto.animalhouse32@vetcaba.com.ar'),
('Salud Animal', 'B', 'contacto.saludanimal33@vetcaba.com.ar'),
('Veterinaria del Parque', 'B', 'contacto.veterinariadelparque34@vetcaba.com.ar'),
('Veterinaria Avellaneda', 'B', 'contacto.veterinariaavellaneda35@vetcaba.com.ar'),
('Clinica Veterinaria Norte', 'A', 'contacto.clinicaveterinarianorte36@vetcaba.com.ar'),
('Veterinaria San Jose', 'B', 'contacto.veterinariasanjose37@vetcaba.com.ar'),
('Veterinaria Santa Rita', 'A', 'contacto.veterinariasantarita38@vetcaba.com.ar'),
('Veterinaria del Sur', 'B', 'contacto.veterinariadelsur39@vetcaba.com.ar'),
('Veterinaria Central', 'A', 'contacto.veterinariacentral40@vetcaba.com.ar'),
('Veterinaria Familiar', 'B', 'contacto.veterinariafamiliar41@vetcaba.com.ar'),
('Veterinaria Don Bosco', 'B', 'contacto.veterinariadonbosco42@vetcaba.com.ar'),
('Veterinaria Aurora', 'A', 'contacto.veterinariaaurora43@vetcaba.com.ar'),
('Veterinaria Esperanza', 'A', 'contacto.veterinariaesperanza44@vetcaba.com.ar'),
('Veterinaria Luna', 'A', 'contacto.veterinarialuna45@vetcaba.com.ar'),
('Veterinaria Sol', 'A', 'contacto.veterinariasol46@vetcaba.com.ar'),
('Veterinaria Estrella', 'B', 'contacto.veterinariaestrella47@vetcaba.com.ar'),
('Veterinaria Rio', 'A', 'contacto.veterinariario48@vetcaba.com.ar'),
('Veterinaria Jardin', 'A', 'contacto.veterinariajardin49@vetcaba.com.ar'),
('Veterinaria Bosque', 'A', 'contacto.veterinariabosque50@vetcaba.com.ar');

-- 2) CODIGO_POSTAL
INSERT INTO CODIGO_POSTAL (NUMERO_CODIGO_POSTAL, BARRIO) VALUES
(1001, 'San Nicolas'),
(1002, 'San Nicolas'),
(1003, 'Monserrat'),
(1004, 'San Telmo'),
(1005, 'San Telmo'),
(1006, 'Retiro'),
(1007, 'Retiro'),
(1008, 'Recoleta'),
(1009, 'Recoleta'),
(1010, 'Balvanera'),
(1015, 'Balvanera'),
(1020, 'Constitucion'),
(1025, 'Boedo'),
(1030, 'Almagro'),
(1035, 'Almagro'),
(1040, 'Caballito'),
(1406, 'Flores'),
(1407, 'Flores'),
(1408, 'Floresta'),
(1414, 'Villa Crespo'),
(1417, 'Chacarita'),
(1419, 'Paternal'),
(1424, 'Parque Chacabuco'),
(1425, 'Palermo'),
(1426, 'Palermo'),
(1427, 'Palermo'),
(1428, 'Belgrano'),
(1429, 'Belgrano'),
(1430, 'Belgrano'),
(1431, 'Belgrano R'),
(1432, 'Nunez'),
(1437, 'Parque Patricios'),
(1439, 'Nueva Pompeya'),
(1440, 'Villa Lugano'),
(1441, 'Villa Riachuelo'),
(1442, 'Boedo'),
(1601, 'Vicente Lopez'),
(1405, 'Caballito'),
(1416, 'Villa del Parque'),
(1418, 'Agronomia'),
(1409, 'Monte Castro'),
(1410, 'Villa Santa Rita'),
(1420, 'Villa Pueyrredon'),
(1158, 'Liniers'),
(1160, 'Liniers'),
(1161, 'Liniers'),
(1162, 'Liniers'),
(1163, 'Liniers'),
(1164, 'Liniers'),
(1165, 'Liniers');

-- 3) SUCURSAL
INSERT INTO SUCURSAL (NOMBRE_SUCURSAL, ESTADO_SUCURSAL, ID_VETERINARIA) VALUES
('Sucursal San Nicolas', 'A', 1),
('Sucursal San Nicolas', 'A', 2),
('Sucursal Monserrat', 'B', 3),
('Sucursal San Telmo', 'A', 4),
('Sucursal San Telmo', 'A', 5),
('Sucursal Retiro', 'A', 6),
('Sucursal Retiro', 'B', 7),
('Sucursal Recoleta', 'A', 8),
('Sucursal Recoleta', 'B', 9),
('Sucursal Balvanera', 'A', 10),
('Sucursal Balvanera', 'A', 11),
('Sucursal Constitucion', 'A', 12),
('Sucursal Boedo', 'A', 13),
('Sucursal Almagro', 'B', 14),
('Sucursal Almagro', 'B', 15),
('Sucursal Caballito', 'B', 16),
('Sucursal Flores', 'A', 17),
('Sucursal Flores', 'A', 18),
('Sucursal Floresta', 'A', 19),
('Sucursal Villa Crespo', 'A', 20),
('Sucursal Chacarita', 'A', 21),
('Sucursal Paternal', 'A', 22),
('Sucursal Parque Chacabuco', 'B', 23),
('Sucursal Palermo', 'B', 24),
('Sucursal Palermo', 'A', 25),
('Sucursal Palermo', 'A', 26),
('Sucursal Belgrano', 'B', 27),
('Sucursal Belgrano', 'A', 28),
('Sucursal Belgrano', 'B', 29),
('Sucursal Belgrano R', 'B', 30),
('Sucursal Nunez', 'B', 31),
('Sucursal Parque Patricios', 'A', 32),
('Sucursal Nueva Pompeya', 'B', 33),
('Sucursal Villa Lugano', 'B', 34),
('Sucursal Villa Riachuelo', 'B', 35),
('Sucursal Boedo', 'B', 36),
('Sucursal Vicente Lopez', 'B', 37),
('Sucursal Caballito', 'B', 38),
('Sucursal Villa del Parque', 'B', 39),
('Sucursal Agronomia', 'A', 40),
('Sucursal Monte Castro', 'A', 41),
('Sucursal Villa Santa Rita', 'B', 42),
('Sucursal Villa Pueyrredon', 'A', 43),
('Sucursal Liniers', 'A', 44),
('Sucursal Liniers', 'A', 45),
('Sucursal Liniers', 'A', 46),
('Sucursal Liniers', 'A', 47),
('Sucursal Liniers', 'B', 48),
('Sucursal Liniers', 'A', 49),
('Sucursal Liniers', 'B', 50);

-- 4) DIRECCION
INSERT INTO DIRECCION
    (ID_SUCURSAL, CALLE, ALTURA, LONGITUD, LATITUD, ID_CODIGO_POSTAL)
VALUES
(1, 'Av. Corrientes', 3226, -58.381592, -34.603722, 1001),
(2, 'Av. Santa Fe', 4981, -58.381592, -34.603722, 1002),
(3, 'Av. Cabildo', 3934, -58.381592, -34.603722, 1003),
(4, 'Av. Rivadavia', 4434, -58.381592, -34.603722, 1004),
(5, 'Av. Cordoba', 2159, -58.381592, -34.603722, 1005),
(6, 'Av. Las Heras', 4632, -58.381592, -34.603722, 1006),
(7, 'Av. Pueyrredon', 194, -58.381592, -34.603722, 1007),
(8, 'Av. Callao', 5672, -58.381592, -34.603722, 1008),
(9, 'Av. Independencia', 6004, -58.381592, -34.603722, 1009),
(10, 'Av. San Juan', 1038, -58.381592, -34.603722, 1010),
(11, 'Av. Belgrano', 5684, -58.381592, -34.603722, 1015),
(12, 'Av. Entre Rios', 4498, -58.381592, -34.603722, 1020),
(13, 'Av. Triunvirato', 6251, -58.381592, -34.603722, 1025),
(14, 'Av. Warnes', 2285, -58.381592, -34.603722, 1030),
(15, 'Av. Forest', 6396, -58.381592, -34.603722, 1035),
(16, 'Av. Juan B. Justo', 5350, -58.381592, -34.603722, 1040),
(17, 'Av. Directorio', 2886, -58.381592, -34.603722, 1406),
(18, 'Av. La Plata', 1013, -58.381592, -34.603722, 1407),
(19, 'Av. Boedo', 2504, -58.381592, -34.603722, 1408),
(20, 'Av. Caseros', 3661, -58.381592, -34.603722, 1414),
(21, 'Humboldt', 1395, -58.381592, -34.603722, 1417),
(22, 'Gurruchaga', 3816, -58.381592, -34.603722, 1419),
(23, 'Honduras', 126, -58.381592, -34.603722, 1424),
(24, 'Thames', 6015, -58.381592, -34.603722, 1425),
(25, 'Guatemala', 5995, -58.381592, -34.603722, 1426),
(26, 'Nicaragua', 2257, -58.381592, -34.603722, 1427),
(27, 'Soler', 4200, -58.381592, -34.603722, 1428),
(28, 'Costa Rica', 6341, -58.381592, -34.603722, 1429),
(29, 'Malabia', 1563, -58.381592, -34.603722, 1430),
(30, 'Scalabrini Ortiz', 4258, -58.381592, -34.603722, 1431),
(31, 'Bonpland', 971, -58.381592, -34.603722, 1432),
(32, 'Fitz Roy', 5222, -58.381592, -34.603722, 1437),
(33, 'Gorriti', 2544, -58.381592, -34.603722, 1439),
(34, 'Cabrera', 5334, -58.381592, -34.603722, 1440),
(35, 'Niceto Vega', 4258, -58.381592, -34.603722, 1441),
(36, 'Maipu', 5088, -58.381592, -34.603722, 1442),
(37, 'Esmeralda', 1729, -58.381592, -34.603722, 1601),
(38, 'Reconquista', 1352, -58.381592, -34.603722, 1405),
(39, 'Suipacha', 3163, -58.381592, -34.603722, 1416),
(40, 'Lavalle', 6346, -58.381592, -34.603722, 1418),
(41, 'Tucuman', 1423, -58.381592, -34.603722, 1409),
(42, 'Viamonte', 4518, -58.381592, -34.603722, 1410),
(43, 'Sarmiento', 6478, -58.381592, -34.603722, 1420),
(44, 'Peru', 4444, -58.381592, -34.603722, 1158),
(45, 'Bolivar', 104, -58.381592, -34.603722, 1160),
(46, 'Defensa', 5006, -58.381592, -34.603722, 1161),
(47, 'Chile', 2755, -58.381592, -34.603722, 1162),
(48, 'Moreno', 4102, -58.381592, -34.603722, 1163),
(49, 'Mexico', 259, -58.381592, -34.603722, 1164),
(50, 'Venezuela', 1016, -58.381592, -34.603722, 1165);

-- 5) CALENDARIO_GUARDIA
INSERT INTO CALENDARIO_GUARDIA (DIA_SEMANA, ES_24_HS, ID_SUCURSAL) VALUES
('Lunes','SI', 1),
('Martes','SI', 2),
('Miercoles','SI', 3),
('Jueves','SI', 4),
('Viernes','NO', 5),
('Sabado','SI', 6),
('Domingo','SI', 7),
('Lunes', 'NO', 8),
('Martes','SI', 9),
('Miercoles', 'NO', 10),
('Jueves','SI', 11),
('Viernes','SI', 12),
('Sabado', 'NO', 13),
('Domingo','SI', 14),
('Lunes','SI', 15),
('Martes','SI', 16),
('Miercoles','SI', 17),
('Jueves','SI', 18),
('Viernes','SI', 19),
('Sabado','SI', 20),
('Domingo','SI', 21),
('Lunes','SI', 22),
('Martes','SI', 23),
('Miercoles','SI', 24),
('Jueves','SI', 25),
('Viernes','SI', 26),
('Sabado','SI', 27),
('Domingo', 'NO', 28),
('Lunes','SI', 29),
('Martes','SI', 30),
('Miercoles','SI', 31),
('Jueves','SI', 32),
('Viernes','SI', 33),
('Sabado', 'NO', 34),
('Domingo','SI', 35),
('Lunes','SI', 36),
('Martes','SI', 37),
('Miercoles','SI', 38),
('Jueves', 'NO', 39),
('Viernes','SI', 40),
('Sabado','SI', 41),
('Domingo','SI', 42),
('Lunes', 'NO', 43),
('Martes','SI', 44),
('Miercoles','SI', 45),
('Jueves','SI', 46),
('Viernes','SI', 47),
('Sabado','SI', 48),
('Domingo','SI', 49),
('Lunes', 'NO', 50);

-- 6) TELEFONO_SUCURSAL
INSERT INTO TELEFONO_SUCURSAL (NUMERO_TELEFONO, ID_SUCURSAL, TIPO_TELEFONO) VALUES
('11156804533', 1, 'Celular'),
('11158651984', 2, 'Celular'),
('1146892612', 3, 'Fijo'),
('1144126559', 4, 'Fijo'),
('1142544139', 5, 'Fijo'),
('1145498350', 6, 'Fijo'),
('1144324006', 7, 'Fijo'),
('11158579355', 8, 'Celular'),
('1144532604', 9, 'Fijo'),
('1146679856', 10, 'Fijo'),
('1149922528', 11, 'Fijo'),
('1141707658', 12, 'Fijo'),
('11158886318', 13, 'Celular'),
('11151960268', 14, 'Celular'),
('11151035499', 15, 'Celular'),
('11158454392', 16, 'Celular'),
('11158973258', 17, 'Celular'),
('1143034566', 18, 'Fijo'),
('1145939883', 19, 'Fijo'),
('1147656138', 20, 'Fijo'),
('1140518811', 21, 'Fijo'),
('1140589320', 22, 'Fijo'),
('1148714044', 23, 'Fijo'),
('1146092113', 24, 'Fijo'),
('1144132964', 25, 'Fijo'),
('1145921651', 26, 'Fijo'),
('1144299565', 27, 'Fijo'),
('11155272309', 28, 'Celular'),
('11154910371', 29, 'Celular'),
('11153144787', 30, 'Celular'),
('11158491423', 31, 'Celular'),
('1140098508', 32, 'Fijo'),
('1140759808', 33, 'Fijo'),
('1145185345', 34, 'Fijo'),
('1149556718', 35, 'Fijo'),
('1149005002', 36, 'Fijo'),
('11155669261', 37, 'Celular'),
('11159900820', 38, 'Celular'),
('11159666108', 39, 'Celular'),
('11152697999', 40, 'Celular'),
('1142702891', 41, 'Fijo'),
('1147603546', 42, 'Fijo'),
('11155616719', 43, 'Celular'),
('1147346617', 44, 'Fijo'),
('1147035325', 45, 'Fijo'),
('11155114966', 46, 'Celular'),
('1140947939', 47, 'Fijo'),
('11151722103', 48, 'Celular'),
('11153143752', 49, 'Celular'),
('11153647859', 50, 'Celular');

-- 7) HORARIO
INSERT INTO HORARIO (HORARIO_APERTURA, HORARIO_CIERRE, ID_SUCURSAL) VALUES
('08:00:00', '22:00:00', 1),
('09:00:00', '19:00:00', 2),
('07:00:00', '19:00:00', 3),
('09:00:00', '20:00:00', 4),
('09:00:00', '19:00:00', 5),
('08:00:00', '20:00:00', 6),
('08:00:00', '20:00:00', 7),
('07:00:00', '21:00:00', 8),
('08:00:00', '19:00:00', 9),
('08:00:00', '20:00:00', 10),
('09:00:00', '20:00:00', 11),
('09:00:00', '19:00:00', 12),
('08:00:00', '22:00:00', 13),
('09:00:00', '20:00:00', 14),
('07:00:00', '20:00:00', 15),
('07:00:00', '22:00:00', 16),
('07:00:00', '20:00:00', 17),
('09:00:00', '21:00:00', 18),
('08:00:00', '20:00:00', 19),
('08:00:00', '20:00:00', 20),
('09:00:00', '19:00:00', 21),
('08:00:00', '19:00:00', 22),
('08:00:00', '20:00:00', 23),
('07:00:00', '22:00:00', 24),
('08:00:00', '21:00:00', 25),
('07:00:00', '20:00:00', 26),
('07:00:00', '20:00:00', 27),
('08:00:00', '21:00:00', 28),
('08:00:00', '19:00:00', 29),
('08:00:00', '21:00:00', 30),
('09:00:00', '22:00:00', 31),
('09:00:00', '21:00:00', 32),
('07:00:00', '19:00:00', 33),
('08:00:00', '20:00:00', 34),
('09:00:00', '21:00:00', 35),
('07:00:00', '19:00:00', 36),
('09:00:00', '22:00:00', 37),
('08:00:00', '21:00:00', 38),
('08:00:00', '19:00:00', 39),
('08:00:00', '20:00:00', 40),
('08:00:00', '19:00:00', 41),
('09:00:00', '22:00:00', 42),
('07:00:00', '20:00:00', 43),
('08:00:00', '22:00:00', 44),
('07:00:00', '21:00:00', 45),
('09:00:00', '21:00:00', 46),
('09:00:00', '19:00:00', 47),
('09:00:00', '21:00:00', 48),
('09:00:00', '21:00:00', 49),
('09:00:00', '22:00:00', 50);

-- 8) DIA_LABORABLE
INSERT INTO DIA_LABORABLE (DIA_SEMANA, ID_HORARIO) VALUES
('Lunes', 1),
('Martes', 2),
('Miercoles', 3),
('Jueves', 4),
('Viernes', 5),
('Sabado', 6),
('Lunes', 7),
('Martes', 8),
('Miercoles', 9),
('Jueves', 10),
('Viernes', 11),
('Sabado', 12),
('Lunes', 13),
('Martes', 14),
('Miercoles', 15),
('Jueves', 16),
('Viernes', 17),
('Sabado', 18),
('Lunes', 19),
('Martes', 20),
('Miercoles', 21),
('Jueves', 22),
('Viernes', 23),
('Sabado', 24),
('Lunes', 25),
('Martes', 26),
('Miercoles', 27),
('Jueves', 28),
('Viernes', 29),
('Sabado', 30),
('Lunes', 31),
('Martes', 32),
('Miercoles', 33),
('Jueves', 34),
('Viernes', 35),
('Sabado', 36),
('Lunes', 37),
('Martes', 38),
('Miercoles', 39),
('Jueves', 40),
('Viernes', 41),
('Sabado', 42),
('Lunes', 43),
('Martes', 44),
('Miercoles', 45),
('Jueves', 46),
('Viernes', 47),
('Sabado', 48),
('Lunes', 49),
('Martes', 50);

-- 9) ESPECIALIDAD
INSERT INTO ESPECIALIDAD (NOMBRE, DESCRIPCION) VALUES
('Clinica General', 'Atencion medica general para todo tipo de animales domesticos'),
('Cirugia', 'Procedimientos quirurgicos generales y de urgencia'),
('Dermatologia', 'Diagnostico y tratamiento de enfermedades de la piel'),
('Cardiologia', 'Evaluacion y tratamiento de afecciones cardiacas'),
('Oftalmologia', 'Diagnostico y tratamiento de enfermedades oculares'),
('Odontologia', 'Salud bucal y tratamiento dental en animales'),
('Traumatologia', 'Tratamiento de fracturas y lesiones oseas'),
('Oncologia', 'Diagnostico y tratamiento de tumores en animales'),
('Neurologia', 'Tratamiento de trastornos del sistema nervioso'),
('Nutricion Animal', 'Planes alimenticios y control de peso'),
('Endocrinologia', 'Tratamiento de trastornos hormonales'),
('Dermatologia Felina', 'Atencion especializada en piel de felinos'),
('Etologia', 'Estudio y correccion del comportamiento animal'),
('Medicina Felina', 'Atencion especializada exclusiva para gatos'),
('Medicina Canina', 'Atencion especializada exclusiva para perros'),
('Medicina de Aves', 'Atencion veterinaria para aves domesticas'),
('Medicina Exotica', 'Atencion para animales exoticos y no convencionales'),
('Reproduccion Animal', 'Servicios de reproduccion y obstetricia'),
('Diagnostico por Imagenes', 'Radiografia y ecografia veterinaria'),
('Laboratorio Clinico', 'Analisis clinicos y de sangre'),
('Vacunacion', 'Plan de vacunacion y prevencion'),
('Desparasitacion', 'Control y prevencion de parasitos'),
('Geriatria Animal', 'Atencion especializada en animales mayores'),
('Rehabilitacion Fisica', 'Fisioterapia y rehabilitacion motriz'),
('Anestesiologia', 'Manejo de anestesia en procedimientos'),
('Medicina Preventiva', 'Chequeos y controles de rutina'),
('Urgencias y Emergencias', 'Atencion de emergencias veterinarias las 24 horas'),
('Internacion', 'Cuidados intensivos e internacion'),
('Peluqueria Canina', 'Estetica y cuidado del pelaje'),
('Banio y Spa', 'Servicios de higiene y bienestar'),
('Adiestramiento', 'Entrenamiento y educacion canina'),
('Medicina Equina', 'Atencion veterinaria para equinos'),
('Medicina de Roedores', 'Atencion para hamsters, cuises y conejos'),
('Medicina de Reptiles', 'Atencion veterinaria para reptiles'),
('Gastroenterologia', 'Tratamiento de trastornos digestivos'),
('Nefrologia', 'Tratamiento de enfermedades renales'),
('Inmunologia', 'Tratamiento de trastornos del sistema inmune'),
('Genetica Veterinaria', 'Asesoramiento genetico y hereditario'),
('Toxicologia', 'Tratamiento de intoxicaciones en animales'),
('Medicina del Deporte Canino', 'Atencion para perros deportistas'),
('Acupuntura Veterinaria', 'Terapias alternativas y acupuntura'),
('Homeopatia Veterinaria', 'Tratamientos homeopaticos'),
('Implantologia Dental', 'Implantes y protesis dentales'),
('Microbiologia', 'Estudio de agentes infecciosos'),
('Parasitologia', 'Estudio especializado de parasitos'),
('Patologia Clinica', 'Diagnostico de enfermedades por biopsias'),
('Medicina Preventiva Felina', 'Controles preventivos para gatos'),
('Medicina Preventiva Canina', 'Controles preventivos para perros'),
('Cuidados Paliativos', 'Atencion en etapas terminales'),
('Banco de Sangre Animal', 'Donacion y transfusion de sangre');

-- 10) SUCURSAL_ESPECIALIDAD
INSERT INTO SUCURSAL_ESPECIALIDAD (ID_SUCURSAL, ID_ESPECIALIDAD) VALUES
(21, 26),
(45, 19),
(36, 9),
(13, 27),
(43, 25),
(44, 48),
(12, 40),
(37, 20),
(26, 36),
(1, 20),
(19, 14),
(28, 38),
(39, 42),
(21, 30),
(29, 29),
(44, 14),
(33, 31),
(48, 11),
(43, 6),
(19, 33),
(43, 41),
(40, 22),
(6, 49),
(16, 44),
(20, 15),
(13, 10),
(2, 3),
(16, 31),
(40, 50),
(5, 30),
(27, 41),
(37, 13),
(46, 45),
(25, 32),
(26, 16),
(10, 42),
(45, 1),
(49, 50),
(7, 50),
(28, 15),
(12, 45),
(34, 30),
(4, 36),
(16, 8),
(30, 9),
(30, 43),
(34, 36),
(39, 21),
(49, 29),
(40, 47);


-- =================
-- CONSULTAS BASICAS
-- =================

-- MAILS DE VETERINARIAS ACTIVAS
SELECT 
    NOMBRE_VETERINARIA, 
    MAIL 
FROM VETERINARIA
WHERE ESTADO_VETERINARIA = 'A'
ORDER BY NOMBRE_VETERINARIA ASC;

-- SUCURSAL CON BARRIO Y CODIGO POSTAL
SELECT 
    S.NOMBRE_SUCURSAL, 
    CP.BARRIO, 
    CP.NUMERO_CODIGO_POSTAL
FROM SUCURSAL S
INNER JOIN DIRECCION D ON S.ID_SUCURSAL = D.ID_SUCURSAL
INNER JOIN CODIGO_POSTAL CP ON D.ID_CODIGO_POSTAL = CP.NUMERO_CODIGO_POSTAL;

-- SUCURSALES QUE TIENEN GUARDA LOS FINDES
SELECT 
    ID_SUCURSAL, 
    DIA_SEMANA, 
    ES_24_HS
FROM CALENDARIO_GUARDIA
WHERE DIA_SEMANA IN ('Sabado', 'Domingo');

-- TOTAL DE  ESPECIALIDADES USADAS
SELECT DISTINCT 
    E.NOMBRE AS NOMBRE_ESPECIALIDAD,
    E.DESCRIPCION
FROM ESPECIALIDAD E
INNER JOIN SUCURSAL_ESPECIALIDAD SE ON E.ID_ESPECIALIDAD = SE.ID_ESPECIALIDAD;

-- SUCURSALES EN PALERMO
SELECT
    S.NOMBRE_SUCURSAL,
    D.CALLE,
    D.ALTURA,
    CP.BARRIO
FROM SUCURSAL S
INNER JOIN DIRECCION D
    ON S.ID_SUCURSAL = D.ID_SUCURSAL
INNER JOIN CODIGO_POSTAL CP
    ON D.ID_CODIGO_POSTAL = CP.NUMERO_CODIGO_POSTAL
WHERE CP.BARRIO = 'Palermo';

-- ===================
-- CONSULTAS AVANZADAS
-- ===================
--CANTIDAD DE ESPECIALIDAD POR SUCURSAL 
SELECT 
    S.NOMBRE_SUCURSAL, 
    COUNT(SE.ID_ESPECIALIDAD) AS CANTIDAD_ESPECIALIDADES
FROM SUCURSAL S
INNER JOIN SUCURSAL_ESPECIALIDAD SE ON S.ID_SUCURSAL = SE.ID_SUCURSAL
GROUP BY S.NOMBRE_SUCURSAL;

--CANTIDAD DE ESPECIALIDAD POR SUCURSAL (PARA LAS QUE TENGA MAS DE 1 ESPECIALIDAD)
SELECT 
    S.NOMBRE_SUCURSAL, 
    COUNT(SE.ID_ESPECIALIDAD) AS CANTIDAD_ESPECIALIDADES
FROM SUCURSAL S
INNER JOIN SUCURSAL_ESPECIALIDAD SE ON S.ID_SUCURSAL = SE.ID_SUCURSAL
GROUP BY S.NOMBRE_SUCURSAL
HAVING COUNT(SE.ID_ESPECIALIDAD) > 1;

--TELEFONO DE SUCURSALES QUE TIENEN GUARDA DE 24 HORAS.
SELECT 
    S.NOMBRE_SUCURSAL,
    T.TIPO_TELEFONO,
    T.NUMERO_TELEFONO
FROM SUCURSAL S
INNER JOIN TELEFONO_SUCURSAL T ON S.ID_SUCURSAL = T.ID_SUCURSAL
WHERE S.ID_SUCURSAL IN (
    SELECT ID_SUCURSAL 
    FROM CALENDARIO_GUARDIA 
    WHERE ES_24_HS = 'SI'
);

-- ======
-- VISTAS
-- ======
-- VISTA QUE DETALLA SUCURSAL ESPECIALIDAD Y DIRECCION
GO
CREATE VIEW VW_Especialidades_Ubicacion AS
SELECT 
    S.NOMBRE_SUCURSAL,
    E.NOMBRE AS ESPECIALIDAD,
    D.CALLE,
    D.ALTURA
FROM SUCURSAL S
INNER JOIN DIRECCION D ON S.ID_SUCURSAL = D.ID_SUCURSAL
INNER JOIN SUCURSAL_ESPECIALIDAD SE ON S.ID_SUCURSAL = SE.ID_SUCURSAL
INNER JOIN ESPECIALIDAD E ON SE.ID_ESPECIALIDAD = E.ID_ESPECIALIDAD
WHERE S.ESTADO_SUCURSAL = 'A';

-- VISTA QUE DETALLA SUCURSAL CON GUARDIA 24 HORAS
GO
CREATE VIEW VW_Guardia_24_Horas AS
SELECT 
    S.NOMBRE_SUCURSAL,
    CG.DIA_SEMANA,
    'Guardia 24 Horas' AS ESTADO
FROM SUCURSAL S
INNER JOIN CALENDARIO_GUARDIA CG ON S.ID_SUCURSAL = CG.ID_SUCURSAL
WHERE CG.ES_24_HS = 'SI'
AND S.ESTADO_SUCURSAL = 'A';

-- VISTA QUE DETALLA SUCURSAL CON GUARDIA PARCIAL Y HORARIOS
GO
CREATE VIEW VW_Guardia_Parcial_Horarios AS
SELECT 
    S.NOMBRE_SUCURSAL,
    DL.DIA_SEMANA,
    H.HORARIO_APERTURA,
    H.HORARIO_CIERRE,
    'Guardia Parcial' AS ESTADO
FROM SUCURSAL S
INNER JOIN HORARIO H ON S.ID_SUCURSAL = H.ID_SUCURSAL
INNER JOIN DIA_LABORABLE DL ON H.ID_HORARIO = DL.ID_HORARIO
INNER JOIN CALENDARIO_GUARDIA CG ON S.ID_SUCURSAL = CG.ID_SUCURSAL 
                                 AND DL.DIA_SEMANA = CG.DIA_SEMANA
WHERE CG.ES_24_HS = 'NO'
AND S.ESTADO_SUCURSAL = 'A';

-- VISTA QUE DETALLA SUCURSAL SIN GUARDIA Y HORARIOS
GO
CREATE VIEW VW_Sin_Guardia_Horarios AS
SELECT 
    S.NOMBRE_SUCURSAL,
    DL.DIA_SEMANA,
    H.HORARIO_APERTURA,
    H.HORARIO_CIERRE,
    'Sin Guardia' AS ESTADO
FROM SUCURSAL S
INNER JOIN HORARIO H ON S.ID_SUCURSAL = H.ID_SUCURSAL
INNER JOIN DIA_LABORABLE DL ON H.ID_HORARIO = DL.ID_HORARIO
LEFT JOIN CALENDARIO_GUARDIA CG ON S.ID_SUCURSAL = CG.ID_SUCURSAL 
                                AND DL.DIA_SEMANA = CG.DIA_SEMANA
WHERE CG.ID_GUARDIA IS NULL
AND S.ESTADO_SUCURSAL = 'A';

-- VISTA QUE DETALLA VETERINARIA ACTIVA CON SUS SUCURSALES ACTIVAS
GO
CREATE VIEW VW_Veterinaria_Y_Sucursales_Activas AS
SELECT 
    V.ID_VETERINARIA,
    V.NOMBRE_VETERINARIA,
    V.MAIL AS MAIL_VETERINARIA,
    S.ID_SUCURSAL,
    S.NOMBRE_SUCURSAL
FROM VETERINARIA V
INNER JOIN SUCURSAL S ON V.ID_VETERINARIA = S.ID_VETERINARIA
WHERE V.ESTADO_VETERINARIA = 'A'
AND S.ESTADO_SUCURSAL = 'A';

-- Muestra qué sucursales tienen guardia 24hs hoy junto con su telefono de contacto
GO
CREATE VIEW VW_URGENCIAS_24HS AS 
SELECT 
    V.NOMBRE_VETERINARIA,
    S.NOMBRE_SUCURSAL,
    CG.DIA_SEMANA AS DIA_GUARDIA,
    TS.NUMERO_TELEFONO,
    TS.TIPO_TELEFONO
FROM CALENDARIO_GUARDIA CG
INNER JOIN SUCURSAL S ON CG.ID_SUCURSAL = S.ID_SUCURSAL
INNER JOIN VETERINARIA V ON S.ID_VETERINARIA = V.ID_VETERINARIA
LEFT JOIN TELEFONO_SUCURSAL TS ON S.ID_SUCURSAL = TS.ID_SUCURSAL
WHERE CG.ES_24_HS = 'SI' 
  AND S.ESTADO_SUCURSAL = 'A' 
  AND V.ESTADO_VETERINARIA = 'A';

-- Muestra las sucursales que ofrecen atencion los dias sabados y domingos
GO
CREATE VIEW VW_GUARDIAS_FIN_DE_SEMANA AS
SELECT 
    S.NOMBRE_SUCURSAL,
    CG.DIA_SEMANA,
    CG.ES_24_HS
FROM CALENDARIO_GUARDIA CG
INNER JOIN SUCURSAL S ON CG.ID_SUCURSAL = S.ID_SUCURSAL
WHERE CG.DIA_SEMANA IN ('Sabado', 'Domingo') 
  AND S.ESTADO_SUCURSAL = 'A';

-- ======
-- TRIGGERS
-- ======
-- TRIGGER QUE IMPIDE ASIGNAR GUARDIA A UNA SUCURSAL QUE SE ENCUENTRA CON ESTADO 1 (INACTIVA)
GO
CREATE TRIGGER TR_No_Guardia_Sucursal_Inactiva
ON CALENDARIO_GUARDIA
AFTER INSERT, UPDATE
AS
BEGIN
    -- Solo bloquea si se intenta ASIGNAR/ACTIVAR una guardia 24hs en una sucursal inactiva.
    -- (Si se está desactivando la guardia, ES_24_HS = 'NO', y eso si debe permitirse,
    -- por ejemplo cuando se da de baja la sucursal con pr_BajaLogicaSucursal).
    IF EXISTS (
        SELECT 1
        FROM inserted I
        INNER JOIN SUCURSAL S ON I.ID_SUCURSAL = S.ID_SUCURSAL
        WHERE S.ESTADO_SUCURSAL = 'B'
          AND I.ES_24_HS = 'SI'
    )
    BEGIN
        RAISERROR('No se pueden asignar guardias activas a una sucursal inactiva.', 16, 1);
        ROLLBACK TRANSACTION;
    END
END;

-- Actualiza el estado de las sucursales a 1 cuando la Veterinaria fue dada de baja (update estado = 1)
GO
CREATE TRIGGER TR_Desactivar_Sucursales_Cascada
ON VETERINARIA
AFTER UPDATE
AS
BEGIN
    IF UPDATE(ESTADO_VETERINARIA)
    BEGIN
        UPDATE S
        SET S.ESTADO_SUCURSAL = 'B'
        FROM SUCURSAL S
        INNER JOIN inserted i ON S.ID_VETERINARIA = i.ID_VETERINARIA
        WHERE i.ESTADO_VETERINARIA = 'B'; 
        PRINT 'Si alguna veterinaria fue desactivada, sus sucursales también pasaron a estado inactivo automáticamente.';
    END
END;

-- Da de baja la sucursal en vez de eliminarla.
GO
CREATE TRIGGER TR_BajaLogica_Sucursal
ON SUCURSAL
INSTEAD OF DELETE
AS
BEGIN
    UPDATE S
    SET ESTADO_SUCURSAL = 'B'
    FROM SUCURSAL S
    INNER JOIN deleted d ON S.ID_SUCURSAL = d.ID_SUCURSAL;
    PRINT 'Por seguridad, las sucursales no se eliminan físicamente. Han sido marcadas como inactivas (Estado = 0).';
END;

-- Evita que el mismo numero de telefono quede asignado a dos sucursales activas distintas
GO
CREATE TRIGGER TR_No_Telefono_Duplicado
ON TELEFONO_SUCURSAL
AFTER INSERT, UPDATE
AS
BEGIN
    IF EXISTS (
        SELECT 1
        FROM inserted I
        INNER JOIN TELEFONO_SUCURSAL T
            ON T.NUMERO_TELEFONO = I.NUMERO_TELEFONO
           AND T.ID_TELEFONO <> I.ID_TELEFONO
        INNER JOIN SUCURSAL S ON T.ID_SUCURSAL = S.ID_SUCURSAL
        WHERE S.ESTADO_SUCURSAL = 'A'
          AND T.ID_SUCURSAL <> I.ID_SUCURSAL
    )
    BEGIN
        RAISERROR('Ese número de teléfono ya está asignado a otra sucursal activa.', 16, 1);
        ROLLBACK TRANSACTION;
    END
END;

-- Si el usuario ingresa una coordenada (latitud o longitud) se le obliga a ingresar la otra
GO
CREATE TRIGGER TR_VALIDAR_COORDENADAS
ON DIRECCION
AFTER INSERT, UPDATE
AS
BEGIN
    IF EXISTS (
        SELECT 1 FROM inserted 
        WHERE (LATITUD IS NOT NULL AND LONGITUD IS NULL) 
           OR (LATITUD IS NULL AND LONGITUD IS NOT NULL)
    )
    BEGIN
        RAISERROR ('Error: Debe ingresar tanto la LATITUD como la LONGITUD, o dejar ambas vacías.', 16, 1);
        ROLLBACK TRANSACTION;
    END
END;

-- Si una sucursal tiene guardia 24hs para un dia especifico no se permite ingresar horario tradicional ese dia
GO
CREATE TRIGGER TR_PREVENIR_HORARIO_EN_GUARDIA
ON DIA_LABORABLE
AFTER INSERT, UPDATE
AS
BEGIN
    IF EXISTS (
        SELECT 1 
        FROM inserted dl
        JOIN HORARIO h ON dl.ID_HORARIO = h.ID_HORARIO
        JOIN CALENDARIO_GUARDIA cg ON h.ID_SUCURSAL = cg.ID_SUCURSAL AND dl.DIA_SEMANA = cg.DIA_SEMANA
        WHERE cg.ES_24_HS = 'SI'
    )
    BEGIN
        RAISERROR ('La sucursal ya cuenta con una guardia de 24hs activa para este día. No requiere horario estándar.', 16, 1);
        ROLLBACK TRANSACTION;
    END
END;

-- =========
-- FUNCIONES
-- =========

-- FUNCION 1 - Verifica si una sucursal tiene Guardia 24hs en un dia especifico
GO
CREATE FUNCTION dbo.fn_TieneGuardia24Horas
(@IdSucursal INT, @DiaSemana VARCHAR(20))
RETURNS VARCHAR(2)
AS
BEGIN
    DECLARE @Resultado VARCHAR(2);

    SELECT @Resultado = ES_24_HS
    FROM CALENDARIO_GUARDIA
    WHERE ID_SUCURSAL = @IdSucursal AND DIA_SEMANA = @DiaSemana;

    RETURN ISNULL(@Resultado, 'No');
END;
GO

SELECT dbo.fn_TieneGuardia24Horas(1, 'Lunes') AS Es24Hs;
SELECT dbo.fn_TieneGuardia24Horas(1, 'Martes') AS Es24Hs;

-- FUNCION 2 - Contador de especialidades por sucursal
GO
CREATE FUNCTION dbo.fn_CantidadEspecialidadesSucursal
(@IdSucursal INT)
RETURNS INT
AS
BEGIN
    DECLARE @Cantidad INT;

    SELECT @Cantidad = COUNT(*)
    FROM SUCURSAL_ESPECIALIDAD
    WHERE ID_SUCURSAL = @IdSucursal;

    RETURN ISNULL(@Cantidad, 0);
END;
GO

SELECT dbo.fn_CantidadEspecialidadesSucursal(1) AS TotalEspecialidades;
SELECT dbo.fn_CantidadEspecialidadesSucursal(21) AS TotalEspecialidades;

-- FUNCION 3 - Obtiene Calle y numero segun sucursal
GO
CREATE FUNCTION FN_Obtener_Direccion_Completa (@IdSucursal INT)
RETURNS VARCHAR(150)
AS
BEGIN
    DECLARE @DireccionArmada VARCHAR(150);

    SELECT @DireccionArmada = CALLE + ' ' + CAST(ALTURA AS VARCHAR)
    FROM DIRECCION
    WHERE ID_SUCURSAL = @IdSucursal;

    RETURN @DireccionArmada;
END;
GO

SELECT NOMBRE_SUCURSAL, dbo.FN_Obtener_Direccion_Completa(ID_SUCURSAL) AS DIRECCION
FROM SUCURSAL
WHERE ID_SUCURSAL = 2;

-- ===============
-- PROCEDIMIENTOS
-- ===============

-- PROCEDIMIENTO 1 - Busca veterinarias activas por barrio
GO
CREATE PROCEDURE pr_BuscarVeterinariasPorBarrio
    @Barrio VARCHAR(50)
AS
BEGIN
    SET NOCOUNT ON;

    SELECT 
        V.NOMBRE_VETERINARIA AS [Veterinaria],
        V.MAIL AS [Correo Electronico],
        S.NOMBRE_SUCURSAL AS [Sucursal],
        D.CALLE + ' ' + CAST(D.ALTURA AS VARCHAR(10)) AS [Direccion],
        CP.NUMERO_CODIGO_POSTAL AS [Codigo Postal]
    FROM VETERINARIA V
    INNER JOIN SUCURSAL S ON V.ID_VETERINARIA = S.ID_VETERINARIA
    INNER JOIN DIRECCION D ON S.ID_SUCURSAL = D.ID_SUCURSAL
    INNER JOIN CODIGO_POSTAL CP ON D.ID_CODIGO_POSTAL = CP.NUMERO_CODIGO_POSTAL
    WHERE CP.BARRIO = @Barrio AND S.ESTADO_SUCURSAL = 'A'; -- Solo sucursales activas
END;
GO

EXEC pr_BuscarVeterinariasPorBarrio 'Liniers';

-- PROCEDIMIENTO 2 - Baja logica de sucursal (y desactivacion de su guardia 24hs)
GO
CREATE PROCEDURE pr_BajaLogicaSucursal
    @IdSucursal INT
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        -- 1. Desactivar la sucursal
        UPDATE SUCURSAL
        SET ESTADO_SUCURSAL = 'B'
        WHERE ID_SUCURSAL = @IdSucursal;

        -- 2. Desactivar las guardias de 24 hs para esa sucursal
        -- (el trigger TR_No_Guardia_Sucursal_Inactiva permite este UPDATE porque
        -- ES_24_HS pasa a 'No', no se esta intentando activar una guardia)
        UPDATE CALENDARIO_GUARDIA
        SET ES_24_HS = 'No'
        WHERE ID_SUCURSAL = @IdSucursal;

        COMMIT TRANSACTION;
        PRINT 'Sucursal y guardias desactivadas correctamente.';
    END TRY
    BEGIN CATCH
        ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END;
GO

EXEC pr_BajaLogicaSucursal 5;

-- PROCEDIMIENTO 3 - Carga tipo y numero de telefono segun sucursal
GO
CREATE PROCEDURE pr_CargarTelefonoSucursal
    @Numero VARCHAR(20),
    @IdSucursal INT,
    @Tipo VARCHAR(20)
AS
BEGIN
    INSERT INTO TELEFONO_SUCURSAL (NUMERO_TELEFONO, ID_SUCURSAL, TIPO_TELEFONO)
    VALUES (@Numero, @IdSucursal, @Tipo);
    PRINT 'El telefono ' + @Numero + ' fue asignado correctamente a la sucursal ' + CAST(@IdSucursal AS VARCHAR) + '.';
END;
GO

EXEC pr_CargarTelefonoSucursal '1121893225', 2, 'Celular';
