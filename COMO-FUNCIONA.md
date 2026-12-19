# Cómo funciona el sistema de estudio ENEM 2027

Guía del flujo de la app: qué pasa cada día, de dónde salen las preguntas y cómo se mide el avance. Esta versión no tiene datos personales: el progreso real y la memoria completa del proyecto están en un repositorio privado.

---

## 0. Cómo está organizada la app (desde 19/12)
Todas las pantallas siguen el mismo orden: **qué hacer → qué falta → información**, y la información queda cerrada hasta que la abres.
- **Hoy:**
  1. **Hoy · o que fazer:** la tarjeta del día (bloques, sesión ♻ o mini-revisión) y la revisión del domingo si toca.
  2. **Pendente:** errores para la sesión ♻, la escalera, rondas o tipos de error que falten, y **Pendentes (n)**, una línea por tema que se abre al tocarla.
  3. **Avisos (n), cerrado:** ayer, backup, re-planificar, hito y temas de revisión.
  - Solo los fallos urgentes (no se pudo guardar, el backup automático falló) quedan arriba.
- **Semana:** un día por línea, con el resumen de sus bloques; se abre al tocar y hoy aparece abierto.
- **Progreso:** 7 secciones numeradas; solo «Esta semana» está abierta.
  1. Esta semana;
  2. Redação, questões oficiais e provas;
  3. Erros e reconsolidação;
  4. Diário;
  5. Temas e aprendizagem;
  6. Ajustes e re-planejar;
  7. Dados e backup.
- **Rotinas:** primero las que se usan (P1, P2, P3, P4, PR, P7, P6q/P6c…) y después «Outras rotinas». Cada una se abre al tocarla.
- **Prompts:** cada modelo se abre al tocarlo.

## 1. La semana

| Día | Bloque 1 · 12:00–13:30 | Bloque 2 · 17:30–19:00 |
|---|---|---|
| Lunes a viernes | **En el bus**: solo el celular, muchas veces sin internet. Clase preparada por la IA. | **En casa**: IA y cuaderno. Corrección y preguntas oficiales. |
| Sábado | «Prova do que já estudei» (preguntas oficiales de lo estudiado) o un simulado completo | Corrección de la prueba en rondas |
| Domingo | Libre | Solo 20 min de revisión (errores atrasados) |

El plan va semana a semana hasta el ENEM 2027. Respeta los prerrequisitos y se reordena según el rendimiento.

---

## 2. El ciclo de un bloque

1. **Preparar amanhã.** La noche anterior se copia el *pacote* del bloque siguiente. Es un prompt ya completo que lleva:
   - el tema;
   - los errores que tocan repasar;
   - temas parecidos ya estudiados;
   - las reglas de la clase;
   - **las preguntas oficiales que se van a hacer después.** Al copiar el pacote, la app fija en ese momento la práctica (o la «Lista oficial») de ese bloque, incluidas las vagas ♻, y el pacote las manda tal cual. Así la clase prepara exactamente lo que sale en casa. Si no se copia el pacote, la lista se arma al abrirla, como antes.
2. **La IA genera la clase** en HTML. Se pega en el bloque y la app la valida: largo, glosario, formato de las preguntas, alternativas parejas.
3. **En el bus** se lee la clase y se responden sus preguntas dentro de la app, sin internet.
4. **En casa:**
   - la **práctica oficial del bloque**: **siempre 6 preguntas** (desde 12/12): 4 reales del INEP del tema y 2 de reconsolidación o de temas anteriores. En los días de lista, la «Lista oficial» también tiene 6. Hacer más del mismo tema en la misma sesión casi no mejora la retención (3 vs 9 problemas: sin diferencia); lo que rinde es repartirlas en días distintos;
   - **primero las oficiales, después la IA** (desde 14/12): la corrección con la IA va al final y cubre la clase y las oficiales juntas. El botón «Copiar prompt de casa» ya lleva todas las respuestas.
   - **Tiempos de casa** (desde 16/12, con la corrección dinámica de ~3–4 min por error):
     - **Mediodía:** oficiales 20 min · pausa 4 · corrección 22 · caderno 10 (solo los pasos borrados si la corrección se alargó) · FIM 4.
     - **Tarde:** oficiales 15 · corrección hasta las 18:55 (mecanismo y transferencia solo si sobra tiempo) · FIM · «Preparar amanhã» 5.
     - **Lista mixta:** lista 20 · pausa 4 · corrección 28 · FIM 4.
     - **Linguagens:** corrección 25 · FIM 5.
     - Si se acaba el horario, se escribe FIM: los errores que faltaron vuelven solos en la revisión y en la escalera ♻.
     - **Datos:** mediana de 82 s por oficial (03–12/12). El 14/12 la práctica de la tarde llevó 29 min, desde que se abrió hasta que se copió el prompt de casa; se recalibra con `state.etapas` cuando haya una semana de datos.
5. **Sincronizar.** Todo se guarda en el celular y se sube solo a GitHub cuando hay internet.

---

### Pausa de fin de año (18/12/2026 → 01/01/2027)
- **Cada día, solo la «Mini-revisão do dia»** (15–20 min, sin IA, funciona sin internet). Son 10 preguntas oficiales:
  - **2 ♻** de tu escalera, que avanzan la cola;
  - **8 de temas ya estudados, una por tema y mezcladas por área:** primero tus errores aún no dominados, después los temas que van cayendo, los flojos y los de revisión vencida. Nunca preguntas vistas en los últimos 3 días.

  Además trae **1 ficha** para recordar la regla antes de verla. Se arma una vez por día y queda guardada. Se marca sola al terminar las 10.
- **Los bloques del plan no aparecen en esos días.** Los 12 temas de la pausa van a **«Pendentes»** con la nota «adiado pela pausa de fim de ano»:
  - Potência elétrica;
  - variação linguística;
  - pH e indicadores;
  - Patrimônio;
  - Estatística: mediana e moda;
  - TIC;
  - Sais e óxidos;
  - Literatura contemporânea;
  - Redação M3, Aplicar M3 y M4;
  - Re-ensino Potências de 10.

  Se hacen en el lugar de un bloque de refuerzo, de un minimódulo, de un día leve o de una semana de consolidación. Sus preguntas oficiales no se liberan hasta que se estudian.
- **Lo que no pasa a Pendentes:** las listas P4 del 29 al 31/12 y el «Refazer 5 erros» del 26/12, porque la mini-revisión los reemplaza.
- **Durante la pausa no hay** sesiones ♻ (la próxima es el 06/01) ni revisión de domingo.
- **El 01/01 a las 18:55** aparece el preparo del 02/01, cuando vuelve el plan normal.

## 3. Cómo está hecha la clase

La clase sigue este orden (varía un poco según la materia):

| Parte | Qué hace | Por qué |
|---|---|---|
| Glosario | Como máximo 12 palabras nuevas, falsos amigos (bilhão ≠ billón) o conectores que engañan (todavia, aliás). Empieza cerrado: **tocar la palabra marcada muestra su definición** | Explicación junto al texto, sin ir y volver |
| Apertura en el bus | 2 errores de días anteriores (no oficiales: esos van a la escalera); 1 por tema, sin repetir temas de los últimos 3 días. Quedan fuera los errores sin enunciado ni tema (como los del diagnóstico ENEM 2009), porque la IA no tendría de dónde sacar el asunto | Recuperación espaciada |
| Preguntas previas | 2 preguntas sobre las 2 ideas más importantes, antes de enseñarlas («chute com honestidade»). El texto marca «← isto responde à PQ1» donde está la respuesta | Intentar antes ayuda a fijar después, pero solo lo preguntado y si la respuesta aparece luego |
| Clase en segmentos | Cada segmento empieza con «Segmento n/3» y la pregunta que responde. Luego **2 situaciones cortas** con el mismo principio y distinta apariencia («¿qué tienen en común?»), y recién ahí la regla en un recuadro. Sigue el **ejemplo resuelto correcto** (un «¿por qué este paso?» en el paso clave) y el **ejemplo práctico** (la 2ª situación resuelta, con la decisión clave en blanco). Después una **refutación** («Muita gente pensa que… Na verdade…»), si se puede con un error propio. Cierra con una **recuperación con mis palabras** (no huecos) y, tras el 3er segmento, la **S4 acumulativa** sobre el segmento 1 | Comparar casos induce el esquema; ejemplo correcto antes del error; recuperar sin copiar fija más; todas las cuentas, una operación por línea |
| Nivel 1 · mezclado | Una pregunta parecida a un tema anterior (hay que decidir qué regla usar) y una de «¿en qué línea está el error?» | Distinguir temas, no solo aplicar la regla recién leída |
| Nivel 2 · leer y planear | Un **ejemplo resuelto de lectura** en 4 líneas (qué pide · datos que uso · qué sobra o qué hay que deducir · regla). Después 2 preguntas originales (no oficiales) tipo ENEM: primero se elige el **plan** (regla + qué sobra), y recién ahí aparecen las alternativas. Q1 en un contexto distinto a los de la clase; Q2 más lejano (otra área u otra representación). Cada una con «meta: 3 min» | Entrena lo que más se falla en el ENEM: leer, plantear y reconocer el tema en un contexto nuevo |
| Revisión para la práctica de hoy | Sección propia (`revisao-pratica`, máx. 350 palabras, fuera del límite de 1.900), justo antes del cierre. Para cada oficial de **otro tema** de la lista: 2–4 líneas con el concepto o la fórmula que exige, sin resolverla. Desde el 17/12 **ya no trae la corrección de los errores ♻**: eso pasó a la sesión «♻ Reconsolidação» | La clase trata solo su tema |
| Cierre · explícalo | Lo último de la clase: sin mirar, explicar el tema a un amigo de 12 años en 3 líneas (la regla · por qué funciona · un ejemplo propio). La respuesta escondida trae un modelo para comparar | Autoexplicación; la clase avisa desde el inicio que al final hay que explicarla |

**Antes de estudiar:** la IA resuelve cada pregunta dos veces por caminos distintos antes de entregar la clase. Al pegarla, la app comprueba que la letra de «Resposta» del texto sea la misma que la del JSON; si no lo es, pide la corrección.

En las materias de lectura, las secciones también terminan con recuperación con mis palabras y una pregunta acumulativa, y los confundibles van lado a lado con el detalle que los distingue. El Nivel 2 usa un texto-base (documento, mapa, charge), sin cuentas.

Las listas de repaso (varios temas a la vez) usan un **mapa de reconocimiento**: pistas de cada tema, con qué se confunde y una **revisión dirigida** (hasta 6 líneas por tema) hecha a partir de las preguntas de la «Lista oficial» ya fijada, agrupadas por tema. Después vienen preguntas de «¿qué tema resuelve esto?» sin las palabras-pista, con pares que se confunden.

**En cada pregunta la app pide:**
- **Certeza:** S (sé), D (dúvida), C (chute).
- **Tipo de error** si se falla, obligatorio en el momento de responder:
  - C conceito;
  - P procedimento/cálculo;
  - I interpretação;
  - M modelagem;
  - S descuido;
  - T tempo.

  El chute y el blanco se registran solos. Los errores de días anteriores no se vuelven a cobrar.
- **Tiempo:** se mide en silencio, solo con la app abierta y la pregunta en pantalla.

«Ver resposta» se desbloquea recién después de marcar una alternativa.

---

## 4. Las preguntas oficiales

- **Banco:** más de 4.000 preguntas oficiales (ENEM y PPL), con el gabarito verificado contra los microdatos del INEP, los parámetros TRI y el tema de cada una.
  - Las ediciones reservadas para simulados quedan ocultas hasta su fecha. El ENEM 2026 está sellado hasta el simulado final.
  - Las preguntas con defecto (texto de apoyo perdido o anuladas por el INEP) quedan fuera. El botón «⚠ Questão com defeito» reporta una.
- **Qué preguntas pueden salir (en todo el app):** solo las que tienen el tema principal **y los temas secundarios** que ya tuvieron clase. Las demás vuelven solas cuando se enseña su tema. Si se falla una pregunta cuyo tema secundario todavía no se vio, la escalera espera esa clase.
- **Listas mixtas («Lista oficial»):** hasta 10 preguntas, sin repetir una pregunta dentro de la lista. Primero entran solo las preguntas cuyo **tema principal** es uno de los temas de la lista; las que entran por un tema secundario solo completan hasta 5. Primero las inéditas y después las vistas hace más tiempo; una pregunta vista en los últimos 14 días solo completa hasta 5, y una de los últimos 3 días nunca entra. La lista queda guardada (desde que se copia el pacote, o desde que se abre) y no cambia al reabrirla.
- **Antes de A–E:** un toque en «Reli a pergunta final», para releer qué se pide.
- **Scroll:** feed de preguntas oficiales de temas ya estudiados, para practicar suelto.

---

## 5. Reconsolidación: la escalera de 4 escalones

Cada error oficial (y cada acierto marcado como chute) entra en la escalera. Los errores con certeza o duda empiezan en N1; los chutes, los blancos y los de ediciones selladas empiezan directo en N2.

| Escalón | Qué es | Cuándo |
|---|---|---|
| N1 | Rehacer la pregunta original | +2 días (solo errores con certeza o duda) |
| N2 | Pregunta gemela: mismo tema y habilidad, dificultad parecida | +3 días |
| N3 | Transferencia: otra habilidad o más difícil (exige certeza) | +7 días |
| N4 | Retención: otra edición (exige certeza) = **consolidado** | +16 días |

- Si se vuelve a fallar (**recaída**), vuelve a N1 (si nunca pasó la original) o a N2, reaparece en 2 días y entra en la cola de la sesión «♻ Reconsolidação».
- **Dónde aparecen:** 2 vagas fijas en la práctica del bloque (0 si la cola está vacía; los lugares libres se llenan con temas anteriores), hasta 12 en la prueba del sábado, los atrasados (2+ días) el domingo, y «♻ Reconsolidação do dia» en los días sin práctica.
- **Sin repetir entre listas:** si una pregunta ya se respondió en otra lista desde la fecha de esta, desaparece. Una ♻ que se falló y se reprograma en el mismo escalón sí vuelve a salir. Si un tema se queda sin preguntas nuevas, vuelve la original.
- **Fichas de error:** «Errei porque … | Regra: … | Reconhecer: …». Se guardan desde la sesión ♻ (líneas «FICHA E…») y desde las rondas de la prueba del sábado, y vuelven a aparecer junto a la pregunta y en el tema.
- **Sesión «♻ Reconsolidação» (desde el 18/12):** la reconsolidación con la IA ya no va pegada a las clases: tiene su propio bloque de 1,5 h.
  - **Cuándo:** un bloque por semana, elegido solo por el app. El orden de preferencia es:
    1. un P5 o P8 (ya son de refuerzo);
    2. un minimódulo;
    3. un re-enseño;
    4. la tarde P2 del miércoles;
    5. otra tarde P2;
    6. una tarde P3.

    Nunca reemplaza una redacción, una prueba ni una lista P4, y no hay sesión en la «reta final» ni en la semana del ENEM. El tema de ese horario va a «Pendentes» y sus oficiales no se liberan hasta que lo hagas.
  - **Sesión extra:** si la cola llega a 14 errores, Hoy ofrece convertir la próxima tarde elegible en ♻ extra (nunca dos sesiones ♻ el mismo día). Lo decides tú y se puede deshacer antes de preparar el pacote.
  - **La cola:** errores oficiales de la escalera que todavía no se corrigieron (sin ficha y sin «corrigido») y que no pasaron ningún nivel, o que recayeron después de la última corrección. Primero las recaídas, después certeza, duda y chute; dentro de cada grupo, los más viejos. Los errores de la práctica de bloques hechos antes del 18/12 cuentan como corregidos ese día, porque el prompt de casa de entonces los corregía todos.
  - **Cómo es (máximo 8 errores):**
    - **Víspera, 18:55:** «Copiar prompt do pacote ♻» fija los errores. La IA hace una clase con la corrección de cada error (por qué atrajo tu letra, la regla, cómo reconocerlo) y una pregunta RC por error.
    - **Bus:** primero las «♻ Questões» oficiales (el escalón de cada error), después la clase ♻.
    - **Casa:** «Copiar prompt da correção ♻», en el mismo chat. Corrección dinámica solo de lo que volviste a errar hoy o acertaste por chute (máximo 5 errores, 7 si la sesión es de mañana). Cada uno termina en «FICHA E…», que se pega para «Salvar fichas».
    - **Al marcar la sesión hecha:** lo demás cuenta como corregido; lo que no entró vuelve en la próxima.

---

## 6. Correcciones

- **Corrección dinámica, un error por vez** (desde 15/12; vale en casa, en las rondas, en la sesión ♻ y en el chat de la clase):
  1. La IA pregunta solo «Você marcou X. Por que escolheu X?», sin decir la correcta ni explicar.
  2. El alumno responde en 1 línea (o «não lembro» / «chutei»).
  3. A partir de lo que él dijo (sin suponer el motivo): en 1 línea, dónde se rompió el razonamiento; después la respuesta correcta y la regla con el paso clave, en hasta 4 líneas.
  4. 1 ejercicio simulado parecido, para reconsolidar.
  5. Corrección en 1–2 líneas, la ficha del error y el siguiente.
  - **Chute o en blanco:** no hay pregunta de «¿por qué?»; empieza con una mini-explicación de 2–3 líneas y sigue con el ejercicio. Acierto por chute: la mini-explicación, sin ejercicio.
  - **Orden:** primero los errores con certeza, después duda, después chute. Todos pasan por el ciclo.
  - Cada mensaje de la IA tiene como máximo 5 líneas; si el alumno pregunta algo en el medio, la respuesta es directa y corta. Después de los errores, lo demás (verificación, caderno) va también de a uno. «FIM» corta.
  - El gabarito manda: la IA no cambia de posición porque se insista, solo si se le muestra un paso de razonamiento correcto.
- **Clase normal (desde el 18/12):** el prompt de casa corrige solo el tema de hoy (la clase y las oficiales de ese tema). Las oficiales ♻ y de otros temas que fallaste aparecen en una lista «NÃO corrija aqui» y van a la cola ♻. Ya no hay micro-corrección R# ni fichas en lote.
- **Prueba del sábado:** la corrección va en **rondas de hasta 4 errores** (E1, E2…), primero los que se respondieron con certeza. Hasta 2 rondas el mismo día; las que sobran quedan para el **sábado** (aparecen todas juntas en Hoje; lo que no se haga vuelve el sábado siguiente). Desde el 18/12, las rondas que sobran ya no reaparecen el sábado siguiente: esos errores entran en la cola de la sesión ♻.

---

## 7. Cómo se mide (pestaña Progresso)

- **Horario real de cada etapa** (desde 14/12, `state.etapas`): abrir la clase, finalizarla, abrir las oficiales, guardar la última, copiar el prompt de casa y pegar «Meus erros». Sirve para ajustar los minutos de cada tramo con datos reales.
- **Reglas de evaluación:**
  - **La 1ª exposición no cuenta:** lo respondido el mismo día en que el tema aparece por primera vez queda solo como referencia.
  - **El día solo da números** (nota 0–10): 40 % desempeño ajustado por dificultad (TRI), 20 % constancia, 15 % ritmo, 15 % calidad de los errores y 10 % volumen.
  - **El veredicto es semanal:** la media de la semana comparada con el normal propio, que es la media de las 4 semanas anteriores.
- **Minha evolução:** nota TRI estimada por área en la escala oficial, ritmo, acierto por dificultad, preguntas inéditas frente a repetidas, retención y cobertura.
- **Acerto e tempo por nível** (últimos 14 días):

  | Fila | Qué muestra |
  |---|---|
  | Nivel 1 de la clase | Acierto y tiempo mediano |
  | Nivel 2 de la clase | Acierto y tiempo mediano |
  | Oficiales inéditas | Acierto y tiempo mediano (referencia: ~3 min por pregunta en el ENEM) |
  | ♻ Oficiales repetidas | Acierto y tiempo mediano, aparte para no inflar a las inéditas |

  Debajo: la distancia entre el Nivel 1 y las oficiales, cuántas veces el plan del Nivel 2 fue correcto y el % de errores de interpretación.
- **Reconsolidación:** embudo por escalón, aprobación, consolidados, cola, atrasados y recaídas.
- **Informe semanal:** cada domingo la IA lee los datos y escribe un informe en el repositorio privado.

---

## 8. Datos y privacidad

- **Dónde se guarda:** todo queda en el celular (localStorage) y se sincroniza con un repositorio **privado** de GitHub: estado, resumen para la IA y clases guardadas.
- **El token de GitHub vive solo en el celular.** No va en el estado, en las copias ni en ningún repositorio.
- **Este repositorio es público:** contiene solo la app, el banco de preguntas oficiales y los PDFs de las pruebas.

## Redacción: la página de la prueba

- **Resumen propio de la redacción (desde 16/12):**
  - **Bloque P7/P7s/P7t/P7p:** no tiene «Minhas respostas» ni «Meus erros». Tiene un solo campo, «Correção da IA», donde se pega el bloque final de la corrección.
  - **Fuera de la revisión espaciada:** la corrección no entra (tampoco los errores de español). Va solo al resumen y a las métricas.
  - **Qué devuelve la IA:** el prompt de corrección le pide, antes de la línea de notas, `FALHAS:` (hasta 6 códigos de un catálogo fijo: C1-ESP, C3-TESE, C5-DETALH…), `PONTO FORTE:` y `META:` (una acción verificable para la próxima redacción).
  - **Ciclo:** desde la segunda redacción, el prompt lleva la meta anterior y las fallas que se repiten, y pide `META ANTERIOR: cumprida | parcial | não cumprida`.
  - **«Resumo da redação»:** aparece debajo del campo y se actualiza al pegar:
    - nota y C1–C5 con ▲/▼ frente a la redacción anterior, el gráfico del total y la nota de la profesora;
    - si se cumplió la meta anterior;
    - punto fuerte;
    - fallas de esta redacción;
    - **fallas que se repiten** (2 de las últimas 3) y las resueltas;
    - la meta para la próxima y la competencia más débil.
  - **Métricas → Redação:** suma la tabla «Falhas mais frequentes» (veces, última, se repite o resuelta) y el historial de metas.
- **Temas inéditos (los 21 desde el 16/12):** la página de la prueba ya está escrita y guardada en el app (`redacao/propostas.json`). El bloque tiene el botón «Proposta (página da prova, textos motivadores)», que abre `redacao/proposta.html`:
  - el cuadro de instrucciones oficial;
  - 4 o 5 textos motivadores de géneros mezclados: artículo de ley transcrito, tabla con datos y texto de órgano o periódico;
  - todos los datos y fuentes reales, verificados el 16/12/2026;
  - el comando oficial;
  - el glosario con el español, cerrado, después de «— depois da prova —».

  El pacote le dice a la IA que no recree los textos. La página se guarda sola para leerla sin internet cuando el bloque está a 2 días o menos.
- **Temas oficiales sin PDF:** el pacote de redacción le pide a la IA la página de la prueba recreada en el formato exacto del INEP:
  - la línea «PROPOSTA SIMULADA · textos motivadores adaptados para treino»;
  - el cuadro «INSTRUÇÕES PARA A REDAÇÃO» con las palabras oficiales (versión 2024);
  - «TEXTOS MOTIVADORES»: de 4 a 6 textos (TEXTO I…), de géneros mezclados como hace el INEP: diccionario o ley, reportaje, artículo académico o de opinión, literatura o canción, tabla-infográfico e imagen descrita; cada uno con su fuente en formato INEP («Disponível em: … Acesso em: … (adaptado).»), solo con autores, órganos y datos reales;
  - el comando oficial, palabra por palabra.

  Nada de glosario ni de ayudas dentro de la página: eso va después, tras la línea «— depois da prova —».
- **Temas oficiales que están en los PDFs del app** (2014, 2015, 2016, 2018 y 2021): el bloque tiene el botón «Proposta oficial (página do caderno do INEP)» con la página real, y el pacote no recrea los textos. La imagen se guarda sola para leerla sin internet cuando el bloque está a 2 días o menos.
- **Pantalla Hoy:** las instrucciones paso a paso están ocultas por defecto; el botón al final de Hoy las vuelve a mostrar.
