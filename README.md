# Custos Fidei

Aplicativo web pessoal para organizar orações, compromissos e rotina. O app é estático e pode ser hospedado no GitHub Pages.

## Usar localmente
Abra `index.html` para testar a interface. Para PWA, offline e notificações, rode por HTTPS ou por um servidor local (por exemplo `python -m http.server 8000`). Os dados são guardados no localStorage deste navegador; use Configurações para exportar/importar um backup.

## Publicação
O workflow em `.github/workflows/pages.yml` publica automaticamente o conteúdo do repositório no GitHub Pages após cada push para `main`. Em Settings → Pages, a fonte precisa estar como GitHub Actions. URL esperada: https://castsamuel.github.io/custosfidei/.

## Notificações
Notificações locais dependem de permissão concedida, navegador compatível e app aberto em primeiro plano; o sistema pode suspender temporizadores móveis. Alertas confiáveis com o app fechado exigem servidor Web Push, chaves VAPID e assinaturas armazenadas em backend. O repositório não inclui credenciais nem afirma oferecer push em segundo plano.

## Calendário litúrgico
A tela consulta a API comunitária `https://liturgia.up.railway.app/v2/` para as leituras e celebração da data. A API não é serviço oficial da CNBB e pode ficar indisponível; confirme celebrações próprias locais com a diocese. Os dados da liturgia precisam de conexão.
