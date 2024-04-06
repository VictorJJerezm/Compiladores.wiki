     <CM-pasillo: ["Condicion"]>
          "Bloque de codigo"
     <QC-pasillo-porque-pasillo> <CM-pasillo: ["Condicion"]>
           "Bloque de codigo"
                <CM-pasillo-porque-gondola><CM-pasillo: ["Condicion"]>
                     "Bloque de codigo"
     <CM-pasillo-porque-pasillo>
          "Bloque de codigo"
     <CM-paso-Fin>
     

Ejemplo:

     <CM-pasillo: [variable1 p_ variable2]>
          <CM-salida: "imprimiendo cadena 1">
     <CM-pasillo-porque-pasillo> <CM-pasillo: [variable1 g_ variable2]>
          <CM-salida: "imprimiendo cadena 2">
               <CM-pasillo-porque-gondola><CM-pasillo: [variable1 ~= variable2]>
                    <CM-salida: "imprimiendo cadena 3">
      <CM-pasillo-porque-pasillo>
          <CM-salida: "imprimiendo cadena 4">
     <CM-pasillo-Fin>