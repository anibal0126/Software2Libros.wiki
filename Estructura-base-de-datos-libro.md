
CREATE TABLE `libros` (
  `idLibro` int(11) NOT NULL,
  `nombre` varchar(150) NOT NULL,
  `autor` varchar(150) NOT NULL,
  `estado` varchar(150) NOT NULL,
  `observaciones` varchar(150) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Volcado de datos para la tabla `libros`
--

INSERT INTO `libros` (`idLibro`, `nombre`, `autor`, `estado`, `observaciones`) VALUES
(1, 'libro2', 'German', 'Vendido', 'Bueno'),
(2, 'Libro2', 'Darwin', 'Vendido', 'Malo');

--
-- Índices para tablas volcadas
--

--
-- Indices de la tabla `libros`
--
ALTER TABLE `libros`
  ADD PRIMARY KEY (`idLibro`);

--
-- AUTO_INCREMENT de las tablas volcadas
--

--
-- AUTO_INCREMENT de la tabla `libros`
--
ALTER TABLE `libros`
  MODIFY `idLibro` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
COMMIT;
