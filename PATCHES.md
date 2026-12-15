# Fork ARTM de terraform-provider-azuread

Ce fork publie des builds du provider officiel `hashicorp/azuread`, avec quelques correctifs
pas encore disponibles dans une release amont. Les configurations Terraform ne changent pas :
la source reste `hashicorp/azuread`, et seule l'installation du provider passe par notre
mirror OCI.

- Mirror : `ghcr.io/artm-mobilite/opentofu-providers/hashicorp/azuread`
- Versions : `X.Y.Z+artm.N` (tag OCI `X.Y.Z_artm.N`), où `X.Y.Z` est la release amont de base

## Registre des patchs

| # | Patch | Origine | Statut amont | Retirer quand |
|---|-------|---------|--------------|---------------|
| 0001 | `azuread_access_package_resource_catalog_association` : filtre `originId eq` après création ([#1977](https://github.com/hashicorp/terraform-provider-azuread/issues/1977)) | [PR #1979](https://github.com/hashicorp/terraform-provider-azuread/pull/1979) | fusionnée, prévue en 3.11.0 | base amont ≥ 3.11.0 |

Règles :

- Un commit par patch, repris avec `git cherry-pick -x` quand il vient de l'amont.
- Chaque patch interne fait aussi l'objet d'une PR amont, sinon on le porte indéfiniment.
- Le moins de patchs possible : c'est ce qui garde la maintenance légère.

## Branches

- `main` : copie de `hashicorp/main`, jamais modifiée.
- `artm/vX.Y` : tag amont `vX.Y.Z`, plus les patchs du registre, plus l'outillage ARTM
  (ce fichier et `.github/workflows/artm-release.yml`). Les workflows HashiCorp sont retirés,
  car ils dépendent de leur infrastructure.

## Publier une version

```bash
git switch artm/v3.10
git tag -s v3.10.0+artm.1 -m "v3.10.0+artm.1"   # ou -a si pas de clé de signature
git push origin v3.10.0+artm.1
```

Le workflow `artm-release` vérifie que le tag est posé sur une branche dérivée de `vX.Y.Z`,
lance les tests unitaires, compile pour linux, darwin et windows, génère une attestation de
provenance, publie dans le mirror OCI et crée la release GitHub. Un tag déjà publié n'est
jamais réécrit : pour corriger une version, on incrémente `+artm.N`.

Le mirror ne doit contenir qu'**une** build `+artm` par version amont : semver ne classe pas
`+artm.1` et `+artm.2` entre elles, et OpenTofu ne saurait pas laquelle choisir. Supprimer la
précédente du package ghcr après avoir publié la nouvelle.

## Passer à une nouvelle release amont

```bash
git fetch upstream --tags
git switch -c artm/v3.11 v3.11.0
git cherry-pick <commit outillage ARTM> <patchs encore nécessaires de artm/v3.10>
```

- Un patch déjà inclus en amont n'est pas repris ; mettre à jour le registre ci-dessus.
- S'il ne reste **aucun** patch, ne rien publier : retirer la configuration `oci_mirror`
  (section suivante) pour revenir au registre officiel. Aucun changement de state ni de `.tf`.

## Utiliser le mirror

Fichier de configuration CLI d'OpenTofu (`TF_CLI_CONFIG_FILE` en CI, `~/.tofurc` sur un poste) :

```hcl
provider_installation {
  oci_mirror {
    repository_template = "ghcr.io/artm-mobilite/opentofu-providers/${namespace}/${type}"
    include             = ["registry.opentofu.org/hashicorp/azuread"]
  }
  direct {
    exclude = ["registry.opentofu.org/hashicorp/azuread"]
  }
}
```

Avec cette configuration, **toutes** les versions de `hashicorp/azuread` viennent du mirror.
OpenTofu ≥ 1.10 est requis. Si le package ghcr est privé, il faut un `docker login ghcr.io`
avec un accès en lecture au package.
