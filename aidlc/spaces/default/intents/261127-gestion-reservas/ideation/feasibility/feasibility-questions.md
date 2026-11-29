# Feasibility Questions — 261127-gestion-reservas

Modo de respuesta (elegido en la primera etapa): Guide me.

## Q1. [Arquitectura] Mecanismo de pago en esta primera versión

Contexto: Q10 confirmó "pago en línea dentro de la plataforma" pero Q8 excluye las pasarelas de pago entre las integraciones externas; hay que decidir cómo se resuelve el pago en esta primera versión (hallazgo R-04 de la revisión de intent-capture).

A. Se admite una pasarela de pago externa: la exclusión de Q8 no aplica al pago
B. El pago se confirma de forma simulada o manual dentro de la plataforma, sin pasarela real
C. El pago se aplaza a una versión posterior; esta versión solo calcula el precio
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: B

## Q2. [Arquitectura] Sistemas existentes con los que integrar

Contexto: el análisis del espacio detectó un proyecto brownfield en Python; hay que saber si este servicio debe conectar con algo que ya existe.

A. Ninguno: servicio nuevo e independiente, sin integración con sistemas existentes
B. Un sistema de datos o archivo existente que hay que conservar y consultar
C. Otro sistema interno (lo describo en Other)
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q3. [Cumplimiento] Requisitos regulatorios aplicables (select all that apply)

Contexto: el servicio trata datos personales de clientes y puede manejar pagos; hay que saber qué marco regulatorio considerar en el diseño.

A. Protección de datos personales (RGPD / LOPD)
B. Cumplimiento de pagos con tarjeta (PCI DSS)
C. Ninguno aplicable además de los legales básicos
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q4. [Tecnología] Stack tecnológico y perfil del equipo

Contexto: el análisis del espacio detectó Python pero ningún framework conocido; la elección condiciona todas las etapas de construcción.

A. Python confirmado; el framework lo propone el arquitecto en etapas posteriores
B. Python con un framework concreto que yo describo
C. Otro stack que yo describo
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q5. [Negocio] Presupuesto y plazo

Contexto: sin fecha ni presupuesto, la viabilidad no se puede valorar.

A. Sin presupuesto ni plazo fijados aún
B. Plazo aproximado que yo describo
C. Presupuesto y plazo fijados que yo describo
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q6. [Organización] Bloqueadores organizativos

Contexto: cambios congelados, prioridades competidas u otros frenos internos afectan a la viabilidad del calendario.

A. No hay bloqueadores conocidos
B. Hay prioridades competidas (lo describo en Other)
C. Hay un change freeze u otra restricción interna (lo describo en Other)
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: A

## Q7. [Plataforma] Servicios y cuentas de nube en uso

Contexto: hay que saber si ya existe infraestructura de nube (cuentas, servicios) o si hay que crearla desde cero.

A. Ninguna cuenta de nube aún; hay que crearla desde cero
B. Ya hay una cuenta con servicios en uso (lo describo en Other)
C. Preferimos otro proveedor de nube o servidor propio (lo describo en Other)
D. Not yet defined
E. Not identified
X. Other (please specify)

[Answer]: X — Para esta versión inicial se buscaría un despliegue en un servicio gratuito como Render Cloud; ya tengo una cuenta en Render, aunque sin servicios desplegados por el momento. (Sí, has entendido bien la pregunta.)

## Consolidated Summary Confirmation

- Mecanismo de pago: el pago se confirma de forma simulada o manual dentro de la plataforma, sin pasarela real en esta primera versión (Q1)
- Sistemas existentes: ninguno; servicio nuevo e independiente, sin integración con sistemas existentes (Q2)
- Requisitos regulatorios: protección de datos personales (RGPD / LOPD); PCI DSS no se seleccionó (Q3)
- Stack tecnológico: Python confirmado; el framework lo propone el arquitecto en etapas posteriores (Q4)
- Presupuesto y plazo: sin presupuesto ni plazo fijados aún (Q5)
- Bloqueadores organizativos: no hay bloqueadores conocidos (Q6)
- Nube: despliegue en Render Cloud (plan gratuito) para esta versión inicial; ya existe una cuenta en Render sin servicios desplegados (Q7, Other)

- Looks correct
- Request changes

[Answer]: Looks correct
