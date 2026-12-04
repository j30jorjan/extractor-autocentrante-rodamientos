# Extractor Autocentrante de Rodamientos — CAD 3D y Simulación FEA

Repositorio técnico con los archivos nativos de modelado tridimensional, planos de fabricación acotados y simulación por elementos finitos (FEA) en **Autodesk Inventor** correspondientes al análisis estructural y rediseño de un extractor autocentrante de dos garras basado en la patente estadounidense **US2360781A**.

## Especificaciones clave del diseño
- **Envolvente operativa:** Rodamientos rígidos de bolas ISO 6200–6300 (caso crítico: **ISO 6005**, ajuste **H7/k5** en seco, $\delta_{\text{máx}} = 0{,}011\text{ mm}$).
- **Carga axial crítica de diseño:** $6{,}2\text{ kN}$ ($6200\text{ N}$), presión interfacial $p_c = 32{,}65\text{ MPa}$.
- **Masa neta total del ensamble:** $1{,}834\text{ kg}$ (10 componentes distintos, 20 piezas totales).
- **Materiales principales:** Acero AISI 4140 bonificado ($S_y = 834{,}3\text{ MPa}$), AISI 1045 450 QT ($S_y = 530{,}0\text{ MPa}$), AISI 1045 225 ANLD ($S_y = 310{,}0\text{ MPa}$) y AISI 1020 107 HR ($S_y = 260{,}0\text{ MPa}$).
- **Rediseño aplicado:** Aumento del diámetro de contacto en la punta de la garra de $d_1 = 2{,}00\text{ mm}$ ($n = 0{,}77$) a $d_1 = 5{,}00\text{ mm}$ ($n = 1{,}22$) y optimización de la manivela a acero AISI 1020 107 HR ($n = 7{,}41$ con una mano).

## Contenido del repositorio
- **`Releases` (`CAD_&_Simulación.zip`):** Paquete completo *Pack and Go* de Autodesk Inventor con el proyecto (`.ipj`), ensamble principal (`.iam`), piezas individuales (`.ipt`) y estudio estático FEA configurado.
- **`Planos_de_extractor.pdf`:** Cuatro hojas de planos de fabricación y ensamble con tolerancias ISO H8/f7 y lista de piezas.

## Instrucciones de apertura en Autodesk Inventor
1. Descargar `CAD_&_Simulació.zip` desde la sección **Releases** y descomprimir la carpeta completa sin alterar su estructura interna.
2. Abrir Autodesk Inventor y activar el archivo de proyecto (`.ipj`) incluido en la carpeta descomprimida.
3. Abrir el ensamble principal (`Ensamble.iam`) y acceder al entorno **Análisis de tensión (Stress Analysis)** para inspeccionar contactos (*Bonded*, *Sliding/No Separation*, *Separation*), malla y resultados de Von Mises y coeficiente de seguridad.

## Autores
- Jorjan A. Madrigal Ugalde (C4G765)
- Raul Lizano Güell (B33768)
- Eric D. Mendoza Gutiérrez (C24800)
- Angel G. Ruiz Arias (C26979)

*Escuela de Ingeniería Mecánica, Universidad de Costa Rica — Diciembre 2026.*
