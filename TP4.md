# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Arnaud Roquet, Mathéo Hertmans <br>
Date de réalisation : 31/03/2025

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

~/2024-2025-Admin-2/<br>
├─ dns/<br>
│&emsp;├─ dns-files/<br>
│&emsp;│&emsp;├─ l1-9.zone<br>
│&emsp;│&emsp;├─ named.conf<br>
│&emsp;├─ docker-compose.yaml<br>
│&emsp;├─ Dockerfile<br>
├─ web/<br>

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ? 

Le repository aura la même structure que le vps. Le wiki aura la structure des templates. 

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

l1-9.ephec-ti.be 
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

Il agissait de manière récursive, ce qui n'est pas idéal dans notre cas.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? <br>
`allow-query-cache {none;}`<br>
`allow-query {any;}`<br>
```
zone "l1-9.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-9.zone";
  allow-transfer {
    none;
  };
```
- Pourquoi interdit-on la récursion ? <br>
Pour des raisons de sécurité, notamment pour se protéger du cache-poisoning <br>
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  <br>
Non, le fournisseur du vps (OVH) s'en occupe <br>


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

[named.conf](https://github.com/Matheo-hrts/2024-2025-Admin-2/blob/main/dns/dns-files/named.conf)<br>

```
options {
	directory "/var/cache/bind";
	version "not currently available";
	allow-query { any; };
	allow-query-cache { none; };
	recursion no;
};

zone "l1-9.ephec-ti.be." {
	type master;
	file "/etc/bind/l1-9.zone";
	allow-transfer {
		none;
	};
};
```
[fichier zone](https://github.com/Matheo-hrts/2024-2025-Admin-2/blob/main/dns/dns-files/l1-9.zone)<br>
```
$ORIGIN l1-9.ephec-ti.be.
$TTL 84600

@	IN	SOA	ns.l1-9.ephec-ti.be.	hostmaster.l1-9.ephec-ti.be. (
			2025031003 ; serial                     
			21600      ; refresh after 6 hours                     
			3600       ; retry after 1 hour                     
			604800     ; expire after 1 week                     
			86400 )    ; minimum TTL of 1 day

	IN	NS	ns.l1-9.ephec-ti.be.

	IN	A	54.36.182.163
ns	IN	A	54.36.182.163
```


Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

`dig @localhost l1-9.ephec-ti.be`
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
`STATUS=NOERRORS`, c-à-d que le DNS fonctionne et que la zone existe bel-et-bien
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

Pour y avoir accès, nous entrons la commande suivante `docker logs dns-2`

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
```
FROM ubuntu/bind9:latest

COPY dns-files/named.conf /etc/bind/named.conf
COPY dns-files/l1-9.zone /etc/bind/l1-9.zone

RUN apt-get update
RUN chown -R bind:bind /etc/bind/
RUN chmod 770 /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
- Comment avez-vous validé votre image ? 

Correctement

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
```
l1-9 IN NS ns.l1-9.ephec-ti.be.
ns.l1-9 IN A 54.36.182.163
```

- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

![image](https://github.com/user-attachments/assets/1d354fec-6c87-4d39-9528-44526c87ac50)

- Expliquez avec vos mots ce que signifie chaque test
> test 1
> test 2
> test 3
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
Les modifiactions effectuées sont les suivantes:<br>
`inline-signing yes;`
`dnssec-policy default;`
- Après redémarrage de votre serveur, quels changements observez-vous? 

Après redémarrage de notre serveur, la zone DNS est maintenant sous protection de DNSSEC grâces aux signatures générées et aux clés associées.

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




