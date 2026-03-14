# 🧠 Paging Simulator & Hardware Monitor

Este proyecto es una herramienta avanzada para visualizar y experimentar con la gestión de memoria (Paginación) de Windows y algoritmos teóricos de reemplazo.

## 🚀 Componentes Principales

1.  **Monitor de Hardware Real (`advanced_paging_simulator.html` + `paging_experiment_bridge.exe`)**:
    *   Visualiza en tiempo real cómo Windows gestiona 64MB de tu RAM física.
    *   Muestra el **Envejecimiento (Aging)** de las páginas (0-7).
    *   Muestra los **Dirty Bits** (páginas modificadas).
    *   Permite interactuar con la RAM: "Tocar" (Leer) o "Escribir" para ensuciar páginas.

2.  **Simulador de Algoritmos Teóricos**:
    *   `page_replacement.cpp`: Simulación de FIFO, LRU, NRU (con bits M/R), Reloj, etc.
    *   `page_table_simulator.html`: Visualización interactiva de una tabla de páginas.

## 🛠️ Requisitos e Instalación

*   **Sistema Operativo**: Windows 10/11.
*   **Archivos necesarios**: 
    *   `paging_experiment_bridge.exe`
    *   `libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll` (deben estar en la misma carpeta).

## 📖 Instrucciones de Uso

1.  **Abrir el Monitor**: Ejecuta `paging_experiment_bridge.exe`. 
    *   *Nota*: Si Windows lo bloquea, haz clic derecho -> Propiedades -> Desbloquear, o añade la carpeta a exclusiones de antivirus.
2.  **Lanzar la Interfaz**: Abre `advanced_paging_simulator.html` en Chrome o Edge.
3.  **Experimentar**:
    *   Haz clic en los cuadros para resetear su edad o re-invocarlos desde el disco.
    *   Usa el modo **ESCRITURA** para ver cómo aparece el "Dirty Bit" (punto naranja).
    *   Usa `ram_stresser.exe` para forzar a Windows a expulsar tus páginas al disco.

## 🔬 Conceptos Clave Implementados

*   **Dirty Bit**: Una página que ha sido escrita y debe guardarse en disco antes de ser cargada.
*   **3-bit Aging**: Windows no usa LRU puro, usa un contador de 3 bits para priorizar qué páginas expulsar.
*   **Working Set**: El conjunto de páginas que Windows mantiene activas en RAM para tu proceso.

---
Desarrollado como parte de las prácticas de Sistemas Operativos.
