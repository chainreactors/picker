---
title: HOAD: el atraco a Active Directory (La Casa de Papel en un laboratorio AD)
url: https://hackpuntes.com/es/posts/labs/hoad/
source: Hackpuntes
date: 2026-12-11
fetch_date: 2026-12-12T16:11:57.083013
---

# HOAD: el atraco a Active Directory (La Casa de Papel en un laboratorio AD)

[Inicio](https://hackpuntes.com/es/)[ ]
Menu

* [ArtÃ­culos](/es/posts/)
* [Writeups](/es/writeups/)
* [Proyectos](/es/projects/)
* [Herramientas](/es/tools/)
* [CategorÃ­as](/es/categories/)
* [Buscar](/es/search/)
* [Sobre mÃ­](/es/pages/about/)
* |
* |

LIGHT
DARK

# HOAD: el atraco a Active Directory (La Casa de Papel en un laboratorio AD)

ð 11 de diciembre de 2026
âï¸ Javier Olmedo
â±ï¸ 14 min

**Tabla de contenido**

* [ðºï¸ El plano del atraco](#-el-plano-del-atraco)
* [ð­ Tokyo: la primera puerta](#-tokyo-la-primera-puerta)
  + [AS-REP roasting](#as-rep-roasting)
  + [Una contraseÃ±a en la descripciÃ³n](#una-contraseÃ±a-en-la-descripciÃ³n)
  + [Kerberoasting](#kerberoasting)
* [ð» Denver: el corazÃ³n de la operaciÃ³n](#-denver-el-corazÃ³n-de-la-operaciÃ³n)
  + [De hr.clerk a ejecuciÃ³n de comandos](#de-hrclerk-a-ejecuciÃ³n-de-comandos)
  + [La contraseÃ±a que alguien subiÃ³ a Git](#la-contraseÃ±a-que-alguien-subiÃ³-a-git)
  + [Un hook en Mint Git (CVE-2026-60004)](#un-hook-en-mint-git-cve-2026-60004)
* [ðï¸ La entrada de visitas: root en LOBBY](#-la-entrada-de-visitas-root-en-lobby)
* [ð Berlin: Domain Admin de The Mint](#-berlin-domain-admin-de-the-mint)
* [ð¦ Palermo y BogotÃ¡: cruzar al Banco y fundir el oro](#-palermo-y-bogotÃ¡-cruzar-al-banco-y-fundir-el-oro)
  + [El plan: SID history entre bosques](#el-plan-sid-history-entre-bosques)
  + [Leer la cuenta gestionada](#leer-la-cuenta-gestionada)
  + [Backup Operators: la caja fuerte](#backup-operators-la-caja-fuerte)
* [ð§® El resumen del botÃ­n](#-el-resumen-del-botÃ­n)
* [ð¡ï¸ Lecciones para el lado defensivo](#-lecciones-para-el-lado-defensivo)

[![HOAD: el atraco a Active Directory (La Casa de Papel en un laboratorio AD)](/images/hoad/hoad-banner.webp)](/images/hoad/hoad-banner.webp)

Hay laboratorios de Active Directory para aburrir, pero casi todos cuentan la misma historia gris de siempre. **HOAD** (*Heist of Active Directory*) es distinto: coge la estructura de [GOAD](https://github.com/Orange-Cyberdefense/GOAD), la pone del revÃ©s y la viste con el atraco de *La Casa de Papel*. Dos bosques, dos objetivos. **The Mint** (`mint.local`), la FÃ¡brica Nacional de Moneda, y **The Bank** (`bank.local`), la cÃ¡mara acorazada. El plan es el de la serie: entrar por una puerta pequeÃ±a, moverse por dentro sin que salte nada y acabar fundiendo el oro.

Este writeup recorre la cadena completa, de principio a fin, tal y como se detona. No es un catÃ¡logo de tÃ©cnicas sueltas: es un camino que encadena un AS-REP con una descripciÃ³n olvidada, un servicio SQL mal configurado, una contraseÃ±a que alguien subiÃ³ a Git, una plantilla de certificado demasiado generosa y, al final, una relaciÃ³n de confianza entre bosques que no es la frontera de seguridad que mucha gente cree.

> ð§ª **El laboratorio es pÃºblico.** HOAD se despliega sobre [Ludus](https://ludus.cloud) con el proveedor de GOAD. Todo el cÃ³digo y los labs estÃ¡n en el [repositorio](https://github.com/JavierOlmedo/HOAD). AquÃ­ se ataca desde una Kali conectada a la *range* por el tÃºnel WireGuard de Ludus, igual que en GOAD.

## ðºï¸ El plano del atraco

Antes de forzar nada, conviene tener el plano. HOAD monta cuatro mÃ¡quinas en una VLAN y dos dominios en bosques separados unidos por una confianza bidireccional:

| MÃ¡quina | Rol | Dominio | SO |
| --- | --- | --- | --- |
| PRINTROOM | DC de The Mint | `mint.local` | Server 2022 |
| CONTROLROOM | Servidor (ADCS, MSSQL, Git) | `mint.local` | Server 2022 |
| LOBBY | Portal web de visitas | `mint.local` | Debian 12 |
| GOLDVAULT | DC de The Bank | `bank.local` | Server 2025 |

La cara visible de The Mint es el portal de visitas escolares que corre en LOBBY. Ese es el primer sitio que mirarÃ­a cualquiera que llegara de fuera.

*El portal de visitas de The Mint: la cara pÃºblica de `mint.local` y el primer sitio que mirarÃ­a cualquiera desde fuera.*
[![HOAD: el atraco a Active Directory (La Casa de Papel en un laboratorio AD)](/images/hoad/hoad_001.webp)](/images/hoad/hoad_001.webp)

El objetivo final es **Domain Admin en los dos dominios** y volcar el NTDS del Banco. Nadie reparte una Kali dentro: te conectas por WireGuard y atacas desde tu mÃ¡quina. El tÃºnel va enrutado, asÃ­ que algunas tÃ©cnicas de difusiÃ³n (LLMNR, NBT-NS) solo funcionan desde dentro de la VLAN, pero la coerciÃ³n y el relay sÃ­ llegan a tu IP de WireGuard en una *range* por defecto de Ludus.

```
# Reconocimiento inicial de la superficie
nxc smb 10.4.10.10   # PRINTROOM   -> mint.local (DC, signing:True)
nxc smb 10.4.10.21   # CONTROLROOM -> mint.local (signing:False, candidato a relay)
nxc smb 10.4.10.11   # GOLDVAULT   -> bank.local (DC, Server 2025)
```

Esa `signing:False` de CONTROLROOM es la primera pista que un usuario malintencionado anotarÃ­a: un DC con la firma obligatoria no se relaya, pero un servidor sin firma sÃ­.

## ð­ Tokyo: la primera puerta

Toda entrada empieza por alguien que no cierra bien. En The Mint hay tres descuidos encadenados que dan el primer punto de apoyo en el dominio.

### AS-REP roasting

`ariadna.cascales`, del taller de impresiÃ³n, tiene desactivada la preautenticaciÃ³n de Kerberos. Eso significa que cualquiera puede pedir su AS-REP y llevarse un material cifrado con su contraseÃ±a, listo para romper offline. Sin tocar una sola credencial.

```
impacket-GetNPUsers 'mint.local/' -dc-ip 10.4.10.10 -no-pass \
  -usersfile users.txt -format hashcat
```

El resto de cuentas devuelven `UF_DONT_REQUIRE_PREAUTH` sin marcar, pero ariadna suelta su hash. Lo pasamos por `john` con el diccionario de siempre:

```
$krb5asrep$23$ariadna.cascales@MINT.LOCAL:df1381b3...
...
ariadna.cascales : hostage
```

### Una contraseÃ±a en la descripciÃ³n

Con `ariadna:hostage` ya somos un usuario del dominio, y un usuario del dominio puede leer el campo `description` de las cuentas. Es uno de esos sitios donde la gente escribe cosas que no deberÃ­a:

```
nxc ldap 10.4.10.10 -u ariadna.cascales -p hostage -M get-desc-users
# hr.clerk  description: HR clerk. Temporary password Mint-Welcome-2019! (change at first logon)
```

El clÃ¡sico “contraseÃ±a temporal, cÃ¡mbiala al entrar” que nadie cambiÃ³. `hr.clerk:Mint-Welcome-2019!` entra sin problema.

### Kerberoasting

El tercer descuido es un SPN. `svc_printing` expone `HTTP/printweb.mint.local`, asÃ­ que podemos pedir su ticket de servicio y romperlo offline:

```
impacket-GetUserSPNs 'mint.local/ariadna.cascales:hostage' -dc-ip 10.4.10.10 -request
# svc_printing : moneymaker   (tras romperlo con hashcat)
```

AquÃ­ un detalle que en entornos modernos marca la diferencia: la cuenta admite RC4 **y** AES, y el DC entrega el ticket con el cifrado mÃ¡s fuerte (AES256, etype 18). Da igual, la contraseÃ±a es dÃ©bil y hashcat la rompe igual, solo que con el modo de AES:

```
hashcat -m 19700 svc_printing_aes.hash /usr/share/wordlists/rockyou.txt
```

> ð¡ **Gotcha:** mucha gente espera un `$krb5tgs$23$` (RC4) y falla al cargarlo en john con el formato por defecto. Si la cuenta tiene AES habilitado, vas a recibir un `$krb5tgs$18$`. O lo rompes con hashcat `-m 19700`, o fuerzas RC4 en la peticiÃ³n. No es que el roasting no funcione: es que estÃ¡s mirando el etype equivocado.

Tres cuentas de dominio con tres tÃ©cnicas distintas. Tokyo ya estÃ¡ dentro.

## ð» Denver: el corazÃ³n de la operaciÃ³n

`CONTROLROOM` es el servidor donde pasan las cosas: la base de datos de nÃ³minas, el servidor Git y la autoridad de certificaciÃ³n. Hay varios caminos para plantar los pies ahÃ­; el mÃ¡s limpio es el de SQL.

### De hr.clerk a ejecuciÃ³n de comandos

`hr.clerk` tiene *login* en el SQL Server, pero sin privilegios. El truco estÃ¡ en `svc_payroll`, la cuenta de servicio del SQL, que **sÃ­** es `sysadmin`. Si hr.clerk puede suplantarla con `EXECUTE AS`, hereda el `sysadmin` y con Ã©l `xp_cmdshell`:

```
-- conectados como MINT\hr.clerk (Windows auth) contra CONTROLROOM
SELECT SYSTEM_USER;                       -- MINT\hr.clerk
EXECUTE AS LOGI...