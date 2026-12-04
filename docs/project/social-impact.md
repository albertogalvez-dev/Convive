# Convive: open source for safer schools

[Español](#español) · [Website](https://conviveaula.com) · [Public demonstration](https://app.conviveaula.com)

## Mission

Convive is an MIT-licensed safeguarding application designed to help Spanish secondary schools address bullying and cyberbullying. Fear of retaliation and uncertainty about where to turn can make it difficult for students to speak up. School professionals need a structured way to assess concerns, document decisions and coordinate follow-up.

Convive provides a low-barrier, account-free reporting journey and a separate professional case-management workspace. It supports human safeguarding decisions rather than automatically determining whether bullying occurred. It is not an emergency service or a replacement for qualified professionals.

## Reach and current status

As of 4 December 2026, the project maintainer reports deployments in four secondary schools in Granada, Spain. This is a maintainer-reported deployment count, not an independently audited adoption metric. The schools' identities, deployment scope, dates, usage and outcomes have not been published or independently verified in this repository.

The publicly accessible demonstration at conviveaula.com and app.conviveaula.com remains fictional-data-only. The reported school deployments are distinct from the public demonstration. Their existence does not establish that real student data is being processed, that any particular school has authorised such processing, or that the project meets regulatory requirements for real-data use. The [real-data governance gate](../governance/README.md) remains in force for the repository.

Convive models published school-bullying protocols for all 17 autonomous communities plus Ceuta and Melilla. This is territorial design coverage, not adoption in 19 jurisdictions.

## Open-source contribution

Convive makes a reusable implementation of a sensitive educational reporting workflow publicly inspectable. Developers and educational technology teams can study, adapt and improve its source-linked protocol modelling, reporting interface, role boundaries and privacy-conscious architecture under the MIT license. Potential reuse is not a claim of existing downstream dependencies.

| Capability | Evidence |
| --- | --- |
| Account-free, mobile-friendly reporting and follow-up | [Product screenshots](../../README.md#fictional-product-evidence), [access map](../access-map.md) |
| Professional assessment and case management | [Technical report](technical-report-en.md) |
| Spanish territorial protocol modelling | [Regulatory context](../discovery/regulatory-context.md) |
| Accessibility and regression testing | [Accessibility baseline](../testing/accessibility.md), [testing strategy](../testing/strategy.md) |
| Security and privacy engineering | [Security documentation](../security/README.md), [security policy](../../SECURITY.md) |
| Mentoring and financial support | [Aircury Summer of Code 2026 acknowledgement](../../NOTICE.md), [public programme announcement mentioning Convive](https://es.linkedin.com/posts/pepe-garc%C3%ADa-ruiz-321433263_summerofcode2026-talentoaircury-desarrollodesoftware-activity-7483411017910325248-grxR) |
| Open-source reuse and contributions | [MIT license](../../LICENSE), [contribution guide](../../CONTRIBUTING.md) |

## Next priorities

- Improve cognitive accessibility and complete assistive-technology reviews.
- Strengthen automated security, privacy and cross-browser regression tests.
- Maintain official territorial protocol sources and improve their traceability.
- Improve documentation, reproducible setup and contribution pathways.
- Document school deployments and feedback with permission, without exposing minors' information.

No reduction in bullying, number of students reached, case count or institutional endorsement is claimed without evidence. Any public school reference should be approved and contain no identifying information about students or their cases.

## Español

Convive es un proyecto de software libre para ayudar a prevenir, comunicar y abordar situaciones de acoso escolar y ciberacoso en institutos españoles. Facilita que el alumnado comunique situaciones sin crear una cuenta y que los profesionales autorizados puedan valorar las comunicaciones, organizar actuaciones y realizar seguimiento. No sustituye a los profesionales ni determina automáticamente si existe acoso.

A fecha de 4 de diciembre de 2026, el responsable del proyecto comunica que Convive está desplegado en cuatro institutos de Granada. La cifra procede del responsable del proyecto; no constituye una auditoría independiente ni acredita por sí sola el tratamiento de datos reales, la autorización institucional o resultados medidos. La demostración pública continúa limitada a datos ficticios. El alcance concreto de los despliegues y sus evidencias podrán documentarse cuando sea posible hacerlo sin comprometer la privacidad.

El código está publicado bajo licencia MIT y el diseño contempla los protocolos publicados de las 17 comunidades autónomas, Ceuta y Melilla. Convive cuenta con apoyo financiero y mentoría del programa Aircury Summer of Code 2026. La prioridad es mejorar la accesibilidad, la seguridad, la mantenibilidad y la posibilidad de reutilización del proyecto por otros equipos educativos y desarrolladores.

Para más información: [memoria técnica en español](technical-report-es.md), [contexto normativo](../discovery/regulatory-context.md) y [documentación de seguridad](../security/README.md).
