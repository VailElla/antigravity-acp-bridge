<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

Un adaptateur local entre un client compatible avec les Responses d’OpenAI et une installation existante d’ACP Antigravity de Google. Il s’agit d’un projet indépendant, et non d’un produit officiel de Google ou d’OpenAI. Vous fournissez l’exécutable upstream, votre propre identifiant autorisé, et un jeton de pont généré localement ; ce répertoire ne contient aucun exécutable, aucune identifiant de compte, aucune abonnement ni configuration privée.

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

Le pont prend en charge les requêtes de réponses en streaming et non en streaming, la liste des modèles, les appels aux outils côté client, la déduplication d’images et la compaction du contexte. Lorsque le budget de texte d’ACP est dépassé, il priorise la première tâche, le message utilisateur le plus récent et l’historique récent, et marque le contenu omis. Il rejette un message utilisateur le plus récent de taille excessive plutôt que de le rejeter silencieusement. Il reconnaît également une interruption spécifique d’ACP et peut réessayer une fois dans le délai existant. Pour les requêtes en streaming lentes, il émet des événements `response.in_progress` afin de maintenir les clients compatibles connectés ; ces événements ne garantissent pas la progression vers l’upstream.

## Frontières de sécurité

- L’écouteur HTTP ne prend en charge que les adresses loopback et nécessite un token bearer pour les endpoints de modèle. D’autres processus disposant de ce token peuvent l’utiliser.
- Un pin SHA-512 attendu verrouille l’exécutable `agy` configuré. Un hash ne prouve que l’identité par rapport au digest fourni ; vérifiez l’exécutable et le digest à l’aide d’une source de confiance **avant** l’installation.
- Le runtime ACP est isolé ; les outils ACP natifs sont désactivés, les demandes de permission sont annulées, et les mises à jour de lancement d’outil natif interrompent la demande. Les outils côté client peuvent encore s’exécuter sous les permissions propres du client.
- Les comptes, les limites de taux, la disponibilité, l’accès régional et l’utilisation acceptable sont déterminés par le fournisseur upstream. Ce projet ne peut pas les garantir.

Veuillez consulter [notes de sécurité](docs/security.md) et l'optionnelle [conception SSH et réseau](docs/ssh-and-network.md) avant d'activer l'accès distant.

## Démarrage rapide

Exigences : Python 3.9 ou ultérieur, un exécutable Antigravity ACP fonctionnel et un accès native autorisé. Les identifiants de modèle ne sont disponibles que si proposés par votre compte upstream. Aucun paquet Python n’est requis pour le pont.

1. Vérifiez le binaire upstream et obtenez son SHA-512 attendu auprès d'une source de confiance. Ensuite, créez un **nouveau** répertoire privé (les chemins existants ne sont jamais remplacés) :

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

Sur Windows, exécutez la commande équivalente dans PowerShell en utilisant `py -3` et le chemin vers `agy.exe`. Pour choisir un nouveau emplacement, ajoutez `--root /path/to/new-dir`. Le script affiche le chemin de configuration, mais ne affiche jamais le jeton généré.

2. Valider et lancer le pont avec ce chemin :

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

Voies de citation contenant des espaces. L’URL par défaut est `http://127.0.0.1:18045` ; `GET /health` n’est pas authentifié, tandis que `/v1/models` et `/v1/responses` nécessitent le token provenant de `auth_token.txt`. Gardez le répertoire de configuration privé.

3. Connectez un client Responses en utilisant `http://127.0.0.1:18045/v1` et le token porteur. Un exemple isolé de Codex se trouve à [docs/codex.md](docs/codex.md). L’aide optionnelle CC Switch peut modifier les données du fournisseur local ; examinez et sauvegardez votre configuration avant d’utiliser ses commandes d’activation.

## Tests

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

Les tests utilisent un exécutable ACP simulé et un serveur HTTP loopback ; ils n’ont pas besoin d’un login upstream. Windows utilise `py -3 -B -m unittest ...`. Le garde de routeur optionnel dispose d’un ensemble de tests distinct et isolé, décrit dans son répertoire.

## Limites

L’adaptateur est une implémentation sous-ensemble, et non une API Responses complète. La disponibilité des modèles et le comportement de l’ACP peuvent changer. L’historique des images est dédupliqué dans un budget de 20 MiB, les images omises étant marquées dans le contexte. Le corps de la requête est limité à 64 MiB. L’historique de texte long est réduit avant envoi ; un modèle peut donc avoir besoin d’un résumé ou d’une référence de fichier à jour pour les détails plus anciens. Le cache `previous_response_id` en mémoire est local au processus et ne survit pas à un redémarrage.

L’exécutable ACP upstream et ce pont ne comportent pas une garantie de support de production. Examinez les modifications, protégez les fichiers locaux et utilisez un espace de travail distinct avant d’intégrer une installation existante.
