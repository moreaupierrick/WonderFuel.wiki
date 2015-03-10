### Installation

Vous pouvez installer l'application sur Firefox OS. Dans ce cas, modifier le fichier suivant : /lib/Datas.js

Remplacer la ligne 12 par la suivante : 
JSZipUtils.getBinaryContent('http://donnees.roulez-eco.fr/opendata/jour ', function(err, data) {

Si vous voulez l'installer sur un serveur équipé de WAMP, remplacer la ligne 12 par la suivante : 
JSZipUtils.getBinaryContent('http://localhost/datas', function(err, data) {
Puis suivez l'aide ci-dessous pour configurer le serveur Web

***

### Configuration d'APACHE pour récupérer le fichier contenant toutes les données

Le fichier à récupérer est un un ZIP qui contient un XML avec toutes les données des stations services de France.

Pour tester avec un serveur Apache (pour le développement), il y a un problème de Cross-Domain. Pour rectifier cela, il faut créer un Proxy :

- Activer les modules Apache suivants : 
   * mod_headers
   * mod_proxy_html
   * mod_proxy_http
   * mod_proxy_connect
   * mod_proxy
   * mod_request
   * mod_rewrite
   * mod_vhost_alias

Attention la suite de la configuration est destiné à un WAMP installé sur un Windows. Si ce n'est pas le cas, ignorer la suite.

- Ouvrir le fichier <code>httpd.conf</code> (Si vous utilisez WAMP, se rendre sur <REPERTOIRE WAMP>\bin\apache\apacheX.X.X\conf puis vous trouverez le fichier "httpd.conf") et décommentez la partie suivante : 
<pre>Include conf/extra/httpd-vhosts.conf</pre> (il faut simplement enlever le # devant)

- Ouvrir le fichier <code>httpd-vhosts.conf</code> dans le répertoire d'Apache (Si vous utilisez WAMP, se rendre sur <REPERTOIRE WAMP>\bin\apache\apacheX.X.X\conf\extra, puis vous trouverez le fichier "httpd-vhosts.conf").

- Dans ce fichier, ajouter les lignes suivantes à la fin du fichier :

`<VirtualHost *:80>`
	`RewriteEngine On`
	`ProxyRequests Off`
	`<Proxy>`
		`Order deny,allow`
		`Allow from all`
	`</Proxy>`
	`ProxyPass /datas http://donnees.roulez-eco.fr/opendata/jour`
`</VirtualHost>`

***

Dans le cas d'un LAMP,

- Ajouter la ligne suivante dans /etc/apache2/site-enabled/000-default :

<VirtualHost *:80>
        ServerName 195.154.73.134
        ProxyPass /datas http://donnees.roulez-eco.fr/opendata/jour
</VirtualHost>

- Redémarrer LAMP

- Puis remplacer la ligne 12 par la suivante : 
JSZipUtils.getBinaryContent('http://localhost/datas', function(err, data) {