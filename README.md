# postureai-despierto

Solo un cronjob de GitHub Actions que visita `/api/salud` del back de PostureAI cada 10 minutos, para que el plan gratis de Render no lo apague.

Es público porque en los repos públicos GitHub Actions es gratis sin límite de minutos. El código de PostureAI vive en otro repo, privado.

Para cambiar la dirección: Settings → Secrets and variables → Actions → Variables → `URL_SALUD`.
