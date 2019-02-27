Create a master table for the beneficiaries that has the following characteristics:

Keys
- Month
- Isapre
- ID beneficiary (rut beneficiario)
- ID main insured (rut cotizante)

Variables
1. month - Periodo Información
2. isapre - Código Aseguradora
3. id_m - RUN persona Cotizante
   - Value 0 to foreigners without RUN, may be updated in the future
4. id_m_alt - Identificación alternativa Cotizante
   - Value 0 if never had alternative ID assigned
   - Value non-0 if foreigner without RUN, keeps value if then has a RUN
5. id_b - RUN Beneficiario
   - Value 0 to foreigners without RUN or unborn
6. id_b_alt - Identificación alternativa beneficiario
7. dob - Fecha Nacimiento Beneficiario
   - 01011800 if unborn
8. dod - Fecha Fallecimiento Cotizante
   - 01011800 if alive or beneficiary (not main insured)
9. male - Sexo Beneficiario
   - F = Femenino
   - M = Masculino
   - X = Carga Nonato
10. civilstatus - Estado Civil Cotizante
    - 0 = Sin Información or beneficiary
    - 1 = Casada (o)
    - 2 = Soltera (o)
    - 3 = Divorciada (o)
    - 4 = Viuda (o)
11. nationality - Nacionalidad Cotizante
    - 0 = Sin Información or beneficiary
    - 1 = Chilena
    - 2 = Extranjera
12. munic - Comuna Cotizante
13. region - Región Cotizante
14. coderel - Código Relación
    - 0 = Cotizante
    - 1 = Cónyuge
    - 2 = Padre
    - 3 = Madre
    - 4 = Hijo
    - 5 = Otros
    - 6 = Conviviente Civil (since 2015)
15. typeben - Tipo Beneficiario
    - 1 = Cotizante titular
    - 2 = Beneficiario Cotizante.
    - 3 = Carga Legal
    - 4 = Carga Médica
16. validity - Vigencia
    - S:Sí (cuando el beneficiario tiene vigencia de beneficios)
    - N:No (cuando el beneficiario aún no tiene vigencia de beneficios)

Restrictions and consistency
- Keep if validity == S
  - Note validity is by isapre, and must check that drops groups of insured, not just the main insured
- Keys: month, isapre, id_m, id_b
  - Keep track of dropped families in a month, so that they are dropped from the entire dataset
- Check that individuals have same dob & gender in different months