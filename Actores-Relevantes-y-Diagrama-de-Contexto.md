**Actores Relevantes:**
* Cliente: Interactúa con el sistema para simular préstamos, enviar solicitudes, firmar contratos y pagar cuotas.
* Burós de crédito (Equifax, DICOM): Entregan información externa para la evaluación de riesgo.
* Banco: Maneja los pagos y registros de fondos; todas las operaciones pasan a través del sistema de préstamos digital.
* Autenticación (Biometría / Clave Única): Verifica identidad del cliente y valida la firma electrónica.
* Canales de Notificación (SMS, email, WhatsApp): Informan sobre vencimientos, pagos y estado del préstamo.

                         +-------------------+
                         |       Cliente     |
                         | Simulación,       |
                         | Solicitud, Firma, |
                         | Pago de cuotas    |
                         +-------------------+
                         ^        |
             Envía/Cobra |        | Envía solicitudes, datos y pagos
             el préstamo |        v
            +---------------------+---------------------+
            |  Sistema de Préstamos Digital (Central)   |<-------------------------                        
            +---------------------+---------------------+                          |
               ^             ^                     ^                               |
               | Consulta    | Verifica            | Envía                         | Realiza y registra los pagos
               | riesgo      | firma               | alertas                       |
               |             |                     |                               |
      +----------------+   +------------------+   +-----------------------+  +-----------+
      |Burós de crédito|   | Autenticación    |   |Canales de Notificación|  | Banco     |
      | Equifax/DICOM  |   | Biométrica/Clave |   | Email, SMS, WhatsApp  |  |           |
      +----------------+   | Única            |   +-----------------------+  +-----------+
                           +------------------+ 
