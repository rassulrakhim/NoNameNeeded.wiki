Die NoNameNeeded-Cloud basiert auf **OpenStack** und **Kubernetes**. Wenn diese beiden Komponenten laufen, dann kann darauf **Sockshop** als Beispiel-Application deployed werden.

1) Als erstes muss OpenStack aufgesetzt werden. Eine Anleitung, wie dies ganz einfach getan werden kann findet sich [hier](https://github.com/rassulrakhim/NoNameNeeded/wiki/OpenStack-Deployment). Dort sind auch Lösungen zu möglichen Fehlern erklärt.
2) Wenn OpenStack aufgesetzt ist und läuft kann darauf anschließend Kubernetes deployed werden. Für das Kubernetes-Deployment kann Kubespray genutzt werden und eine Anleitung dafür ist [hier](https://github.com/rassulrakhim/NoNameNeeded/wiki/Kubernetes-Deployment) zu finden.
3) Um das SetUp zu testen kann im Folgenden Sockshop mit Monitoring aufgesetzt werden. Wie man zuerst Sockshop und dann dazu passendes Monitoring deployed ist [hier](https://github.com/rassulrakhim/NoNameNeeded/wiki/Sockshop) erklärt.
