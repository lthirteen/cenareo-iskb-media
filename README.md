# cenareo-iskb-media

Hébergement public des médias référencés par les articles de l'**ISKB Cenareo** (Internal Support Knowledge Base, repo privé `cenareo-iskb`).

## Pourquoi ce repo

Les bodies des articles Notion de l'ISKB référencent des images / vidéos extraites des guides Stonly Cenareo (`help.cenareo.com`). Les URLs originales `media.stonly.com/...?s=<signature>` ont des signatures éphémères et cassent visuellement les articles après quelques jours.

Ce repo sert d'**hébergement stable** pour ces binaires, accessible via raw GitHub :

```
https://raw.githubusercontent.com/lthirteen/cenareo-iskb-media/main/<mediaId>.<ext>
```

Les médias sont déjà publics sur le help center Cenareo — ce repo est leur miroir stable, rien de sensible.

## Structure

Plate, indexée par `mediaId` (UUID Stonly) :

```
af3405b9-9923-46f8-b668-8f71129d147a.png  # player allumé (G1)
ab1ffcce-adf6-410b-93ba-97975caa9e91.jpg  # player éteint (G1)
...
```

41 médias au total : 39 images (PNG/JPG) + 2 vidéos MP4. ~13 MB.

## Provenance

Téléchargés depuis Stonly par `scripts/download_media.py` (dans `cenareo-iskb`) à partir de `state/article_media_manifest.json`, lui-même produit par `scripts/crawl_stonly.py` à partir des 5 guides FR.

Re-télécharger en cas de mise à jour Stonly :

```bash
cd ../cenareo-iskb
python3 scripts/crawl_stonly.py "<URL guide>" > state/crawls_v2/guide_N.json
# régénérer state/article_media_manifest.json
# puis re-runner le download
```

## Maintenance

- Ne jamais committer de médias hallucinés ou inventés — uniquement ceux extraits par le parser Stonly.
- Le mapping `mediaId → article Notion` vit dans `cenareo-iskb/state/article_media_manifest.json`.
