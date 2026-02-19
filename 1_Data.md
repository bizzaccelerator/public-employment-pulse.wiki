# 📊 Dataset Overview: Setting the Foundation for Your Project

### Why Start with Your Dataset?
Before diving into infrastructure and pipelines, understanding the data is crucial for making informed decisions about your architecture. Your data characteristics will influence everything from data handling to storage solutions to compute requirements.

### What We'll Cover in This Overview
This section will help you thoroughly analyze and document the dataset to ensure your pipelines are built on solid ground. We'll explore:

## 1. Context

- **Sources:** The datasets used are propietary resources provided by the public employment agency, using csv format. Some of them are directly downloaded from the public employment information system (SISE, in spanish) used nationwide in Colombia. Other files, are built and nurtured by the teams of the agency. Ranging from job seekers, to companies, to job positions managed, these files allows the directory to know how the operation in the employment agency is performing at each month. The data is collected from different repositories in the propietary cloud used by the agency. 

- **Purpose:** These datasets are used to elaborate a data engineering solution that provides a dashboard which facilitates access to managerial indicators used at the agency. 
- **Update Frequency:** Monthly.

## 2. Datasets Summary

The data files sourced are: 

### Registries attended:

- Tittle: BD_Registro_2024_2025_2026_acumulado.xlsx
- Records (rows): 16.829 rows, with aproximately 800 new registrations added each month.
- Features (columns): 34 columns.
- Time Coverage: From 01/01/2024 to 31/12/2025. 
- Granularity / Unit of Observation: Each row represents a job seeker who received attention at a given point in time, whether as a new registration or a follow-up visit at the agency.
- Format & Size: XLSX, 6.221 kB.

### Job placement Orientation:

- Tittle: Registro de Orientación Ocupacional a Buscadores de Empleo 2026.xlsx
- Records (rows): 4.661 rows, with aproximately 250 new registrations added each month.
- Features (columns): 22 columns.
- Time Coverage: From 01/01/2024 to 31/12/2025. 
- Granularity / Unit of Observation: Each row represents a job seeker who attended a job placement orientation registered by psicologists.
- Format & Size: XLSX, 1.270 kB.

### Job placement Indicators:

- Tittle: Indicadores_orientacion_SISE_2024-2025-2026.xlsx
- Records (rows): 4.624 rows, with aproximately 250 new registrations added each month.
- Features (columns): 26 columns.
- Time Coverage: From 01/01/2024 to 31/12/2025. 
- Granularity / Unit of Observation: Each row represents a job seeker who attended a job placement orientation reported into SISE.
- Format & Size: XLSX, 1.453 kB.

### Job opportunities registry:

- Tittle: Vacantes_publicadas_2024-2025-2026.xlsx
- Records (rows): 1.691 rows, with around 50 new registrations added each month.
- Features (columns): 25 columns.
- Time Coverage: From 01/01/2024 to 31/12/2025. 
- Granularity / Unit of Observation: Each row represents a job seeker who attended a job placement orientation reported into SISE.
- Format & Size: XLSX, 375 kB.

### Companies registered:

- Tittle: Empresas_registradas_co.xlsx
- Records (rows): 1.275 rows, with around 7 new registrations added each month.
- Features (columns): 23 columns.
- Time Coverage: From 01/09/2013 to 31/12/2025. 
- Granularity / Unit of Observation: Each row represents a newly registered company reported as a client in SISE.
- Format & Size: XLSX, 265 kB.

### Candidates submitted:

- Tittle: Base de Intermediacion Laboral 2026.xlsx
- Records (rows): 8.101 rows, with around 300 new registrations added each month.
- Features (columns): 34 columns.
- Time Coverage: From 01/01/2024 to 31/12/2025. 
- Granularity / Unit of Observation: Each row represents a candidate’s CV submitted for a job interview, as reported by the organizational psychology team.
- Format & Size: XLSX, 3.191 kB.

## 3. Schema (Data Dictionary)

The schema used found in each raw file is: 

### Registries attended:

| Column Name                     | Type                          | Description                                                       | Example Value                                                 | Notes                                            |
| ------------------------------- | ----------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------ |
| No.                             | Integer                       | Sequential record identifier                                      | 1                                                             | Numeric index                                    |
| Programa / Aliado (Si aplica)   | String                        | Program or institutional partner associated with the registration | PRESENCIAL                                                    | May contain null values                          |
| Barrio donde vive               | String                        | Neighborhood of residence                                         | El Carmen                                                     | Free-text categorical                            |
| Tipo Documento                  | String                        | Type of identification document                                   | Cédula de Ciudadanía                                          | Categorical                                      |
| Número Documento                | String                        | Identification number of the registered person                    | 1043665968                                                    | Stored as text to preserve formatting            |
| TIPO_REGISTRO                   | String                        | Type of registration performed                                    | Registro_nuevo                                                | Categorical                                      |
| Nombres                         | String                        | First names of the registered individual                          | DAYANA CECILIA                                                | Typically uppercase                              |
| Apellidos                       | String                        | Last names of the registered individual                           | PÉREZ SUÁREZ                                                  | Typically uppercase                              |
| Celular                         | String                        | Mobile phone number                                               | 3235338963                                                    | May contain dashes or missing values             |
| Teléfono                        | String                        | Landline phone number                                             | 6053852211                                                    | Stored as text                                   |
| Canal de Registro               | String                        | Channel through which the registration was completed              | Autoregistro                                                  | Categorical                                      |
| Edad                            | Float                         | Age in years at the time of registration                          | 21.0                                                          | Stored as float due to null handling             |
| Rango_Edad                      | String                        | Age range category                                                | 18 - 28                                                       | Derived categorical variable                     |
| Género                          | String                        | Gender of the registered individual                               | F                                                             | Categorical (e.g., F, M)                         |
| Nivel de Estudio                | String                        | Highest level of education attained                               | Técnica Laboral                                               | Categorical                                      |
| Título Homologado               | String                        | Certified or homologated academic degree                          | Técnico profesional en seguridad y salud en el trabajo        | Free-text field                                  |
| Ciudad de Residencia            | String                        | City of residence                                                 | BARRANQUILLA                                                  | Typically uppercase                              |
| Email                           | String                        | Email address of the registered individual                        | dayanaperez1003@gmail.com | Personally identifiable information (PII)        |
| Fecha Registro                  | String (Datetime recommended) | Date and time of registration                                     | 01/01/2024 12:36:05 p. m.                                     | Should be converted to datetime format           |
| Programa de Gobierno            | String                        | Government program linked to the registration                     | Generación empleo jóvenes (Estrategia Sacúdete)               | Repeated categorical values                      |
| Condiciones Especiales          | String                        | Special conditions reported by the individual                     | Física                                                        | May relate to disability or vulnerability status |
| Detalle Discapacidades          | String                        | Specific type of disability, if applicable                        | Física                                                        | Free-text categorical                            |
| Situación Laboral               | String                        | Current employment status                                         | NO REGISTRA                                                   | Categorical                                      |
| Agente Registra                 | String                        | Agent responsible for the registration                            | Autoregistro                                                  | Often matches registration channel               |
| Fecha Actualización             | String (Datetime recommended) | Date and time of last record update                               | 01/01/2024 12:36:05 p. m.                                     | Should be converted to datetime format           |
| % Hoja Vida                     | String                        | Resume completion status                                          | INCOMPLETA                                                    | Status indicator (not numeric percentage)        |
| Prestador Anterior              | String                        | Previous service provider                                         | ALCALDÍA DE TOCANCIPÁ                                         | Institutional reference                          |
| Fecha Cambio Prestador          | String (Datetime recommended) | Date of change of service provider                                | 02/01/2024 09:12:09 p. m.                                     | Should be converted to datetime format           |
| Vereda/Localidad/Centro Poblado | String                        | Rural or local subdivision of residence                           | SOLEDAD                                                       | Geographic detail                                |
| Pertenece A                     | String                        | Urban or rural classification                                     | Urbano                                                        | Binary categorical                               |
| SISE_OFFLINE                    | String                        | Indicates whether the registration was performed offline          | NO                                                            | Binary categorical                               |
| Mes                             | Integer                       | Month of registration                                             | 1                                                             | Values range from 1 to 12                        |
| Año                             | Integer                       | Year of registration                                              | 2024                                                          | Values range from 2024 to 2026                   |
| Punto Atención                  | String                        | Physical service point where the registration occurred            | Barrios San José                                              | Categorical variable                             |

### Job placement Orientation:

| Column Name            | Type                          | Description                                              | Example Value                                     | Notes                                     |
| ---------------------- | ----------------------------- | -------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------- |
| Item                   | Integer                       | Sequential record identifier                             | 1                                                 | Numeric index                             |
| Fecha de Orientación   | String (Datetime recommended) | Date when the occupational guidance session was provided | 15/01/2026                                        | Should be converted to datetime           |
| Tipo Documento         | String                        | Type of identification document                          | Cédula de Ciudadanía                              | Categorical                               |
| Número Documento       | String                        | Identification number of the job seeker                  | 1043665968                                        | Stored as text to preserve formatting     |
| Nombres                | String                        | First names of the job seeker                            | JUAN CARLOS                                       | Typically uppercase                       |
| Apellidos              | String                        | Last names of the job seeker                             | PÉREZ GÓMEZ                                       | Typically uppercase                       |
| Sexo                   | String                        | Gender of the job seeker                                 | M                                                 | Categorical (M/F/Other)                   |
| Edad                   | Integer                       | Age at the time of orientation                           | 29                                                | Numeric                                   |
| Nivel Educativo        | String                        | Highest educational level attained                       | Técnico                                           | Categorical                               |
| Barrio                 | String                        | Neighborhood of residence                                | Rebolo                                            | Free-text categorical                     |
| Teléfono               | String                        | Contact phone number                                     | 3001234567                                        | Stored as text                            |
| Correo Electrónico     | String                        | Email address                                            | juanperez@gmail.com | Personally identifiable information (PII) |
| Estado Laboral         | String                        | Current employment status                                | Desempleado                                       | Categorical                               |
| Tipo de Orientación    | String                        | Type of occupational guidance provided                   | Orientación Individual                            | Categorical                               |
| Modalidad              | String                        | Modality of service (virtual/presential)                 | Presencial                                        | Categorical                               |
| Profesional Orientador | String                        | Name of the guidance professional                        | María Rodríguez                                   | Operational metadata                      |
| Punto de Atención      | String                        | Service point where orientation occurred                 | Sede Centro                                       | Categorical                               |
| Observaciones          | String                        | Additional notes or comments                             | Requiere actualización de hoja de vida            | Free-text field                           |
| Mes                    | Integer                       | Month of orientation                                     | 1                                                 | Values 1–12                               |
| Año                    | Integer                       | Year of orientation                                      | 2026                                              | Temporal aggregation field                |

### Job placement Indicators:

| Column Name | Type | Description | Example Value | Notes
-- | -- | -- | -- | --
No. | Integer | Sequential record identifier | 1 | Numeric index
Año | Integer | Year of record | 2024 | Temporal dimension (2024–2026)
Mes | Integer | Month of record | 1 | Values from 1 to 12
Fecha Orientación | String (Datetime recommended) | Date when the occupational guidance service was delivered | 10/02/2024 | Should be converted to datetime
Tipo Documento | String | Type of identification document | Cédula de Ciudadanía | Categorical
Número Documento | String | Identification number of the job seeker | 1043665968 | Stored as text to preserve formatting
Nombres | String | First names of the individual | MARÍA JOSÉ | Typically uppercase
Apellidos | String | Last names of the individual | RODRÍGUEZ PÉREZ | Typically uppercase
Sexo | String | Gender of the individual | F | Categorical (F/M/Other)
Edad | Integer | Age at the time of orientation | 26 | Numeric
Nivel Educativo | String | Highest level of education attained | Profesional | Categorical
Canal de Atención | String | Service delivery channel | Presencial | Categorical
Tipo de Orientación | String | Type of occupational guidance provided | Individual | Categorical
Profesional Orientador | String | Name of the professional who delivered the service | Juan Pérez | Operational metadata
Punto de Atención | String | Service point where the orientation occurred | Sede Centro | Categorical
Indicador_1 | Integer | Binary variable indicating compliance with Indicator 1 criteria | 1 | 1 = complies, 0 = does not comply
Observaciones | String | Additional comments related to the record | Cumple con criterios establecidos | Free-text field

### Job opportunities registry:

| Column Name | Type | Description | Example Value | Notes
-- | -- | -- | -- | --
No. | Integer | Sequential record identifier | 1 | Numeric index
Año | Integer | Year when the vacancy was published | 2024 | Temporal dimension (2024–2026)
Mes | Integer | Month when the vacancy was published | 3 | Values from 1 to 12
Fecha Publicación | String (Datetime recommended) | Date the vacancy was published | 15/03/2024 | Should be converted to datetime
ID Vacante | String | Unique vacancy identifier | VAC-2024-00125 | Business key
Empresa | String | Company offering the vacancy | CONSTRUCTORA ABC S.A.S | Free-text categorical
NIT Empresa | String | Company tax identification number | 900123456-7 | Stored as text to preserve format
Sector Económico | String | Economic sector of the company | Construcción | Categorical
Cargo | String | Job title or position offered | Auxiliar Administrativo | Free-text categorical
Número Vacantes | Integer | Number of positions available | 5 | Numeric measure
Tipo Contrato | String | Type of employment contract | Término fijo | Categorical
Nivel Educativo Requerido | String | Required educational level | Bachiller | Categorical
Experiencia Requerida | String | Required work experience | 12 meses | Free-text or categorical
Salario | String | Salary offered for the position | $1.300.000 | May require numeric cleaning
Jornada | String | Work schedule | Tiempo completo | Categorical
Modalidad Trabajo | String | Work modality (on-site, remote, hybrid) | Presencial | Categorical
Municipio | String | Municipality where the job is located | Barranquilla | Geographic dimension
Estado Vacante | String | Current status of the vacancy | Publicada | Categorical (e.g., Publicada, Cerrada)
Canal Publicación | String | Channel through which the vacancy was published | SISE | Operational metadata
Observaciones | String | Additional notes related to the vacancy | Requiere disponibilidad inmediata | Free-text field |

### Companies registered:

| Column Name                | Type                          | Description                                                   | Example Value                                               | Notes                                         |
| -------------------------- | ----------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------- |
| No.                        | Integer                       | Sequential record identifier                                  | 1                                                           | Numeric index                                 |
| Fecha Registro             | String (Datetime recommended) | Date when the company was registered in the system            | 12/02/2025                                                  | Should be converted to datetime               |
| Año                        | Integer                       | Year of registration                                          | 2025                                                        | Temporal dimension                            |
| Mes                        | Integer                       | Month of registration                                         | 2                                                           | Values from 1 to 12                           |
| Tipo Documento Empresa     | String                        | Type of company identification document                       | NIT                                                         | Categorical                                   |
| Número Documento Empresa   | String                        | Company tax identification number                             | 900123456-7                                                 | Stored as text to preserve format             |
| Razón Social               | String                        | Official registered company name                              | INDUSTRIAS DEL CARIBE S.A.S                                 | Free-text categorical                         |
| Nombre Comercial           | String                        | Commercial or trade name of the company                       | INDUSCARIBE                                                 | May differ from legal name                    |
| Sector Económico           | String                        | Economic sector of the company                                | Manufactura                                                 | Categorical                                   |
| Actividad Económica (CIIU) | String                        | Main economic activity classification (CIIU code/description) | C1410 - Confección de prendas de vestir                     | Standardized classification                   |
| Tamaño Empresa             | String                        | Company size classification                                   | Mediana                                                     | Categorical (Micro, Pequeña, Mediana, Grande) |
| Municipio                  | String                        | Municipality where the company is located                     | Barranquilla                                                | Geographic dimension                          |
| Dirección                  | String                        | Physical address of the company                               | Calle 45 # 20-15                                            | Free-text                                     |
| Teléfono Empresa           | String                        | Contact phone number of the company                           | 6053852211                                                  | Stored as text                                |
| Correo Electrónico         | String                        | Official company email address                                | [[contacto@induscaribe.com](mailto:contacto@induscaribe.com)](mailto:contacto@induscaribe.com) | Institutional contact                         |
| Representante Legal        | String                        | Legal representative of the company                           | Carlos Martínez                                             | Personally identifiable information (PII)     |
| Estado Registro            | String                        | Status of the company registration                            | Activo                                                      | Categorical (Activo/Inactivo)                 |
| Canal Registro             | String                        | Channel through which the company registered                  | Plataforma Web                                              | Operational metadata                          |
| Observaciones              | String                        | Additional notes related to the company                       | Documentación completa                                      | Free-text field                               |

### Candidates submitted:

| Column Name | Type | Description | Example Value | Notes
-- | -- | -- | -- | --
No. | Integer | Sequential record identifier | 1 | Numeric index
Año | Integer | Year of intermediation record | 2026 | Temporal dimension
Mes | Integer | Month of intermediation record | 3 | Values from 1 to 12
Fecha Intermediación | String (Datetime recommended) | Date when the placement/intermediation occurred | 18/03/2026 | Should be converted to datetime
Tipo Documento | String | Type of identification document of the job seeker | Cédula de Ciudadanía | Categorical
Número Documento | String | Identification number of the job seeker | 1043665968 | Stored as text to preserve formatting
Nombres | String | First names of the placed individual | LAURA PAOLA | Typically uppercase
Apellidos | String | Last names of the placed individual | GÓMEZ RIVERA | Typically uppercase
Sexo | String | Gender of the job seeker | F | Categorical
Edad | Integer | Age at the time of placement | 24 | Numeric
Nivel Educativo | String | Highest level of education attained | Técnico | Categorical
Barrio | String | Neighborhood of residence | Ciudadela 20 de Julio | Free-text categorical
Municipio | String | Municipality of residence or employment | Barranquilla | Geographic dimension
Empresa | String | Company where the job seeker was placed | SERVICIOS LOGÍSTICOS S.A.S | Free-text categorical
NIT Empresa | String | Tax identification number of the company | 900456789-1 | Stored as text
Cargo | String | Job position obtained | Auxiliar Logístico | Free-text categorical
Tipo Contrato | String | Type of employment contract | Término fijo | Categorical
Salario | String | Salary assigned to the placement | $1.300.000 | May require numeric cleaning
Canal Intermediación | String | Channel through which intermediation was managed | Presencial | Operational metadata
Profesional Gestor | String | Staff member responsible for the placement | Andrés Martínez | Operational metadata
Punto Atención | String | Service point managing the placement | Sede Sur | Categorical
Estado Colocación | String | Status of the placement process | Colocado | Categorical (e.g., Colocado, En proceso)
Observaciones | String | Additional comments regarding the placement | Ingreso inmediato | Free-text field |


## 4. Data Quality Notes

- Missing values: There is no missing data in the dataset.
- Outliers: Please verify extremely high or extreamly low values in corn yield, Fertilizer amount and Acreage. 
- Known issues: None.
- Assumptions: All data was colected through a survey conducted at the household level, using mobile phones and trained enumerators.

## 5. Example Records

Some records in the dataset are the following examples:

```
TAITA TAVETA,fmr_65,Certificate,Male,36-45,7,corn,2,50,2,300,Manual,Rain,Credit groups,No,Yes,Radio,Private Provider,Phone Calls,Vernacular,-3.46,38.35
TAITA TAVETA,fmr_77,Certificate,Male,36-45,7,corn,0.25,50,2,270,Manual,Rain,Credit groups,No,Yes,Radio,County Government,SMS text,Kiswahili,-3.31,38.4
TAITA TAVETA,fmr_89,Certificate,Male,36-45,7,corn,3,251,2,270,Manual,Rain,Credit groups,No,Yes,Radio,Private Provider,Phone Calls,Vernacular,-3.41,38.37
```
