Handbuch findest Du hier: http://central.sonatype.org/pages/ossrh-guide.html

Erst mal einen Account anlegen: https://issues.sonatype.org/secure/Signup!default.jspa


$HOME/.sbt/(sbt-version)/sonatype.sbt

`credentials += Credentials("Sonatype Nexus Repository Manager",`
        `"oss.sonatype.org",`
        `"(Sonatype user name)",`
        `"(Sonatype password)")`



GPG Key anlegen
sbt>  pgp-cmd gen-key

hier public key hochladen http://pgp.mit.edu:11371/

Der Rest ist im release plugin schon konfiguriert.
Mit diesem Plugin https://github.com/xerial/sbt-sonatype


Upon release, your component will be published to Central: this typically occurs within 10 minutes, though updates to search can take up to two hours.