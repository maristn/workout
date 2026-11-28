# workout

Controle pessoal dos dias completos de dois programas da [Darebee](https://darebee.com):

- [Back and Core](https://darebee.com/programs/back-and-core.html) — 30 dias
- [Mobility](https://darebee.com/programs/mobility-program.html) — 28 dias

HTML/CSS/JS puro, sem build. Cada programa tem progresso e anotações próprios, salvos no `localStorage`
do navegador; use **Exportar backup** para guardar uma cópia (um único arquivo com os dois programas).
Funciona offline (menos as imagens do Darebee) e pode ser instalado na tela inicial do celular quando servido por HTTPS (GitHub Pages).

Links diretos: `#backcore` e `#mobility`.

Testar localmente: `python3 -I -m http.server` nesta pasta e abrir `http://localhost:8000`.
