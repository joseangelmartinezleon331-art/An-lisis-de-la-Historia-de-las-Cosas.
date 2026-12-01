\documentclass[12pt,a4paper]{article}

% Codificación y fuente
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[spanish]{babel}
\usepackage{lmodern}

% Diseño de página, márgenes y encabezados
\usepackage[margin=2.5cm, headheight=15pt]{geometry}
\usepackage{fancyhdr}
\usepackage{titlesec}
\usepackage{xcolor}
\usepackage{enumitem}
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{hyperref}

% Colores temáticos
\definecolor{PrimaryGreen}{RGB}{34, 110, 68}
\definecolor{SoftGreen}{RGB}{235, 245, 239}
\definecolor{DarkText}{RGB}{33, 37, 41}
\definecolor{MutedGray}{RGB}{108, 117, 125}

% Configuración de hipervínculos
\hypersetup{
    colorlinks=true,
    linkcolor=PrimaryGreen,
    urlcolor=PrimaryGreen,
    citecolor=PrimaryGreen,
    pdftitle={Resumen: La Historia de las Cosas},
    pdfauthor={Estudiante}
}

% Formato de secciones
\titleformat{\section}
  {\Large\bfseries\color{PrimaryGreen}}
  {\thesection.}{0.7em}{}
  [\vspace{2pt}{\color{PrimaryGreen}\hrule height 0.8pt}]

\titleformat{\subsection}
  {\large\bfseries\color{DarkText}}
  {\thesubsection}{0.6em}{}

% Encabezado y pie de página
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\small\color{MutedGray}La Historia de las Cosas --- Resumen Analítico}
\fancyhead[R]{\small\color{MutedGray}\thepage}
\renewcommand{\headrulewidth}{0.4pt}

% Color base del texto
\color{DarkText}

\begin{document}

% ==========================================
% PORTADA
% ==========================================
\begin{titlepage}
    \thispagestyle{empty}
    \centering
    \vspace*{1.5cm}

    {\large\bfseries\color{MutedGray} UNIVERSIDAD / INSTITUCIÓN EDUCATIVA}\\[0.25cm]
    {\normalsize\color{MutedGray} Nombre de la asignatura o curso}\\[2.2cm]

    {\color{PrimaryGreen}\rule{\linewidth}{1.5pt}}\\[0.5cm]
    {\Huge\bfseries\color{PrimaryGreen} La Historia de las Cosas}\\[0.3cm]
    {\Large\bfseries\color{DarkText} Análisis del sistema lineal de producción, consumo y desecho}\\[0.3cm]
    {\color{PrimaryGreen}\rule{\linewidth}{1.5pt}}\\[1.2cm]

    {\large Resumen basado en el documental \textit{The Story of Stuff}}\\[0.25cm]
    {\normalsize\url{https://www.youtube.com/watch?v=ykfp1WvVqAY}}\\[2.5cm]

    \begin{tabular}{@{}ll@{}}
        \textbf{Elaborado por:} & Tu Nombre Completo \\[0.25cm]
        \textbf{Docente:} & Nombre del Profesor/a \\[0.25cm]
        \textbf{Fecha:} & \today
    \end{tabular}

    \vfill
    {\small\color{MutedGray} Documento generado en \LaTeX}
\end{titlepage}

% ==========================================
% ÍNDICE
% ==========================================
\tableofcontents
\newpage

% ==========================================
% CONTENIDO
% ==========================================
\section{Introducción y el problema del sistema lineal}
El documental \textit{La Historia de las Cosas} examina el ciclo de vida de los productos cotidianos a través de lo que los libros denominan la \textbf{economía de los materiales}:
\begin{center}
    \textbf{Extracción $\rightarrow$ Producción $\rightarrow$ Distribución $\rightarrow$ Consumo $\rightarrow$ Disposición}
\end{center}

La tesis central del relato es que este modelo funciona como un \textbf{sistema lineal} dentro de un \textbf{planeta finito}. Operar un esquema de flujo unidireccional sin límites ni ciclos cerrados choca de frente con los límites ecológicos y sociales reales. Además, el diagrama convencional oculta aspectos clave:
\begin{itemize}[leftmargin=1.5em]
    \item \textbf{Las personas:} Quienes viven, trabajan y sufren los impactos en cada etapa no tienen el mismo peso ni voz.
    \item \textbf{El papel del gobierno y las corporaciones:} Se señala que de las 100 mayores economías del mundo, 51 son empresas, lo que ha generado desequilibrios cuando el poder corporativo pesa más que el deber del Estado de proteger a la ciudadanía.
\end{itemize}

\section{Etapas de la economía de los materiales}

\subsection{Extracción}
La extracción consiste en obtener recursos naturales mediante tala, minería, perforación y explotación de ecosistemas. El documental destaca que en las últimas tres décadas se consumió alrededor de un tercio de los recursos naturales del planeta y advierte sobre la pérdida acelerada de bosques nativos, pesquerías y agua potable.

Se expone el desequilibrio en el reparto de recursos y residuos (mencionando que Estados Unidos, con cerca del 5\,\% de la población mundial, concentra alrededor del 30\,\% del uso de recursos y generación de desechos) y cómo la escasez local empuja a obtener materias primas en otros territorios, afectando a comunidades locales que no se benefician proporcionalmente.

\subsection{Producción}
En esta fase se combina energía y recursos naturales con sustancias químicas para fabricar productos. El video alerta sobre el uso de decenas de miles de químicos sintéticos comerciales sin evaluación exhaustiva de sus efectos combinados o a largo plazo sobre la salud humana y el medio ambiente.

Entre los ejemplos mencionados se encuentran los retardantes de llama bromados (utilizados en espumas, muebles y electrónicos), la bioacumulación de tóxicos en la cadena alimentaria (llegando a detectarse en la leche materna), los riesgos laborales para trabajadores de fábricas y el desplazamiento de instalaciones contaminantes junto con sus emisiones tóxicas.

\subsection{Distribución}
La distribución busca vender los productos rápidamente manteniendo precios bajos para sostener el ritmo de ventas e inventarios. El documental introduce el concepto de \textbf{externalización de costos}: el precio en tienda no refleja los costos reales ocultos en la cadena productiva.

Para ilustrarlo, se plantea el ejemplo de un radio de bajo costo cuyos componentes y ensamblaje atraviesan distintos países. Los costos no contabilizados recaen en la degradación ambiental, problemas de salud, precariedad laboral o trabajo infantil en cadenas de suministro globales.

\subsection{Consumo}
El consumo se presenta como el motor principal del sistema actual, impulsado tras la Segunda Guerra Mundial mediante estrategias orientadas a acelerar el reemplazo de bienes y vincular la identidad y el estatus personal con el acto de comprar. Se destacan dos mecanismos centrales:
\begin{itemize}[leftmargin=1.5em]
    \item \textbf{Obsolescencia programada:} Diseñar productos para que fallen, se vuelvan obsoletos o sean difíciles de reparar y actualizar en poco tiempo.
    \item \textbf{Obsolescencia percibida:} Cambiar la apariencia, la moda o el diseño para hacer que objetos aún funcionales parezcan anticuados o socialmente superados.
\end{itemize}

Asimismo, se señala la exposición constante a la publicidad y el ciclo de trabajar más para sostener el gasto, con poco tiempo libre y sin que el aumento de bienes materiales se traduzca necesariamente en mayor bienestar.

\subsection{Disposición}
Al final del ciclo, los residuos terminan en rellenos sanitarios o incineradores. El video enfatiza que incinerar basura libera contaminantes al aire y puede generar sustancias altamente tóxicas como las dioxinas, además de que parte de los desechos se exporta a otros países.

Sobre el reciclaje, se aclara que es útil para reducir presión sobre materias primas y residuos domésticos, pero \textbf{no basta por sí solo}: por cada unidad de residuo doméstico se generan muchas más unidades de desechos previos en la extracción y producción (\textit{residuos río arriba}), y numerosos productos combinan materiales difíciles o imposibles de separar.

\section{Síntesis comparativa del ciclo}

\begin{table}[htbp]
    \centering
    \renewcommand{\arraystretch}{1.25}
    \begin{tabularx}{\textwidth}{>{\bfseries\color{PrimaryGreen}}l X X}
        \toprule
        Etapa & Dinámica principal & Riesgos e impactos señalados \\
        \midrule
        Extracción & Obtención de materias primas & Agotamiento de recursos, deforestación, afectación a comunidades \\
        Producción & Transformación con energía y químicos & Tóxicos en productos y ambiente, riesgos en salud y trabajo \\
        Distribución & Venta rápida a bajo precio & Externalización de costos sociales y ambientales \\
        Consumo & Compra continua y reemplazo & Obsolescencia programada y percibida, presión publicitaria \\
        Disposición & Rellenos, incineración y reciclaje & Contaminación, dioxinas, límites del reciclaje frente a residuos previos \\
        \bottomrule
    \end{tabularx}
    \caption{Resumen de las cinco fases descritas en el documental.}
\end{table}

\section{Conclusiones y puntos de intervención}
El documental concluye que el sistema actual no es una ley natural inevitable, sino una construcción humana que puede rediseñarse. Dado que el problema abarca múltiples puntos, existen distintos espacios de acción: defensa de ecosistemas, química verde, producción limpia, derechos laborales, comercio justo, regulación pública orientada al bien común y modelos de \textbf{basura cero}, \textbf{ciclo cerrado} y \textbf{energías renovables}.

La propuesta final consiste en pasar de un modelo lineal basado en el derroche hacia una economía circular y equitativa que proteja tanto a las personas como al entorno.

\end{document}
