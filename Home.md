#Installation

L'installation de l'application peut se faire sur Firefox OS ou bien sur un serveur. 

***

##A. Installation sur Firefox OS
Modifier le fichier **/lib/Datas.js** en remplaçant la ligne 12 par : 
`JSZipUtils.getBinaryContent('http://donnees.roulez-eco.fr/opendata/jour ', function(err, data) {`.

***

##B. Installation sur un serveur LAMP

1. Dans le fichier `/etc/apache2/site-enabled/000-default`, ajouter les lignes suivantes :

		<VirtualHost *:80>
        	ServerName 195.154.73.134
        	ProxyPass /datas http://donnees.roulez-eco.fr/opendata/jour
		</VirtualHost>

2. Redémarrer le serveur LAMP.

3. Modifier le fichier **/lib/Datas.js** en remplaçant la ligne 12 par : 
`JSZipUtils.getBinaryContent('http://localhost/datas', function(err, data) {`.

***

##C. Installation sur un serveur WAMP
1. Modifier le fichier **/lib/Datas.js** en remplaçant la ligne 12 par : 
`JSZipUtils.getBinaryContent('http://localhost/datas', function(err, data) {`.

Puis suivez l'aide ci-dessous pour configurer le serveur Web.

### Configuration d'Apache pour récupérer le fichier contenant toutes les données

1. Récupérer le ZIP qui contient un XML avec toutes les données des stations services de France : `TODO INDIQUER L'URL`

2. Créer un proxy pour résoudre le problème de Cross-Domain, en **activant les modules Apache suivants** : 
   	* mod_headers
   	* mod_proxy_html
   	* mod_proxy_http
   	* mod_proxy_connect
   	* mod_proxy
   	* mod_request
   	* mod_rewrite
   	* mod_vhost_alias

3. Ouvrir le fichier `httpd.conf`. Se rendre sur _<REPERTOIRE WAMP>\bin\apache\apacheX.X.X\conf_ puis vous trouverez le fichier "httpd.conf" et décommentez la partie suivante en retirant le # : 
`Include conf/extra/httpd-vhosts.conf`

4. Se rendre sur _<REPERTOIRE WAMP>\bin\apache\apacheX.X.X\conf\extra_ dans le fichier `httpd-vhosts.conf`, ajouter les lignes suivantes :

		<VirtualHost *:80>
			RewriteEngine On
			ProxyRequests Off
			<Proxy>
				Order deny,allow
				Allow from all
			</Proxy>
			ProxyPass /datas http://donnees.roulez-eco.fr/opendata/jour
		</VirtualHost>