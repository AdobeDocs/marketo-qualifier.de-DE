---
title: Erstellen und Verwalten von ausgehenden Workflows
description: Erfahren Sie, wie Sie ausgehende Workflows erstellen, personalisierte Touchpoint-E-Mails schreiben und in der Vorschau anzeigen und die Kontaktaufnahme in [!DNL Adobe Marketo Qualifier] überprüfen.
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/n3FbuiM2zF9QSqaKx1bhBSdbsf-w7vEsEGjCQTBo3g4'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: abf46024-b86e-4240-96ee-3f23636dfc27
    internal-label: Outbound Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: 92d32a16dfd0db17d152b5c50deea23c08e0c55f
workflow-type: tm+mt
source-wordcount: '5279'
ht-degree: 0%
---

# Ausgehende Workflows

Ein ausgehender Workflow ist eine zielgesteuerte Outreach-Kadenz. Definieren Sie die Zielgruppen- und Zielgruppenkriterien. Die KI schlägt dann eine Multitouch-Kadenz vor. Schreiben Sie den E-Mail-Inhalt selbst, verwenden Sie von KI geschriebene Abschnitte oder kombinieren Sie beides. Bevor Sie die Kadenz aktivieren, überprüfen und genehmigen Sie jede E-Mail.

Um Ihre Workflows zu durchsuchen, wählen Sie **[!UICONTROL Ausgehende Workflows]** im linken Navigationsbereich aus.

![Landingpage für ausgehende Workflows mit der Registerkarte „Durchsuchen“ und Workflow-Tabelle](assets/outbound-workflows-default.png){width="800" zoomable="yes"}

Ein ausgehender Workflow verbindet vier Elemente:

* **Ziel** - Das Ergebnis, das Sie von der Kontaktaufnahme erwarten, z. B. die Buchung eines Discovery-Aufrufs oder die Erhöhung der Ereignisregistrierung.
* **Zielgruppenfilter** - Bedingungen, die bestimmen, welche potenziellen Kunden infrage kommen.
* **Touchpoint-Kadenz**: Die sortierte Abfolge von E-Mail-, Telefonanruf- und LinkedInMail-Schritten.
* **Personalisierter E-Mail-Inhalt**: Es wurden Kopien, Personalisierungs-Token, Datenfragen und von KI geschriebene Abschnitte korrigiert, die für jeden Interessenten aufgelöst werden.

Die KI verwendet das Ziel, Zielgruppenfilter vorzuschlagen, die Kadenz zu entwerfen, Touchpoint-Eingabeaufforderungen zu entwerfen und jede generierte E-Mail zu personalisieren.

## Schlüsselkonzepte

| Konzept | Beschreibung |
| --- | --- |
| **Ausgehender Workflow** | Eine wiederverwendbare ausgehende Aktivität, die durch ein Ziel, Zielgruppenbestimmungsfilter, Kadenz und Einstellungen definiert ist. |
| **Ziel** | Was die Öffentlichkeitsarbeit leisten sollte. |
| **Touchpoint** | Ein Schritt in der Kadenz (E-Mail, Telefonanruf oder LinkedInMail), geplant relativ zur Registrierung. |
| **Touchpoint-Inhalt** | Betreff und Text, den Sie für einen E-Mail-Schritt konfigurieren, einschließlich festgelegtem Text, Personalisierungs-Token, Datenfragen und KI-Anweisungen. |
| **Personalization-Token** | Ein Platzhalter für ein CRM- oder Marketo-Feld mit optionalem Standardtext, wenn der Interessent keinen Wert hat. |
| **Datenfrage** | Eine Frage, deren Antwort aus den Marketo-Daten des Interessenten abgerufen und in die E-Mail eingefügt wird. |
| **KI-Anweisung** | Anweisungen für einen bestimmten Abschnitt, den AI für jeden potenziellen Kunden schreibt, während Text außerhalb der Anweisungen unverändert bleibt. |
| **Vorschau** | Beispiel-E-Mail, die für einen ausgewählten Interessenten generiert wird, damit Sie den Touchpoint überprüfen können, bevor Sie Interessenten hinzufügen. Bei der Vorschau wird keine E-Mail gesendet und der Interessent wird nicht registriert. |
| **Kadenz** | Die vollständige Sequenz von Touchpoints: wie viele, in welcher Reihenfolge und an welchen Tagen. |
| **Zielgruppenbestimmungsfilter** | Eine Bedingung, die den ausgehenden Workflow auf eine Untergruppe von potenziellen Kunden beschränkt. |
| **Entwurf** | Eine generierte E-Mail, die noch nicht genehmigt wurde. Jeder Entwurf zeigt an, ob er alle Qualitätsprüfungen bestanden hat oder bearbeitet werden muss. |
| **Qualitätsprüfungen** | Prüft, ob die erstellten Entwürfe vor der Genehmigung hinsichtlich Anweisungen, Schreibqualität und Formatierung bewertet werden. |
| **Argumentation** | Die Erklärung der KI, wie sie eine bestimmte E-Mail geschrieben hat, einschließlich der verwendeten Signale und Datenquellen. |
| **Registrierung** | Entwürfe eines Interessenten validieren , wodurch die Kadenz und die Warteschlangen der E-Mails aktiviert werden, die im Versandfenster des ausgehenden Workflows gesendet werden sollen. |

In den folgenden Abschnitten wird beschrieben, wie Sie einen ausgehenden Workflow erstellen, generierte E-Mails überprüfen, Interessenten genehmigen und ausgehende Workflows verwalten.

## Ausgehenden Workflow erstellen

Durch die kompakte Konfiguration wird die Workflow-Einrichtung rund um das Ziel, die Zielgruppenbestimmung, die Touchpoints und die Einstellungen organisiert. Verwenden Sie die Abschnittsnavigation, um zwischen ihnen zu wechseln. Um E-Mails zu generieren, speichern Sie den Workflow und fügen Sie Interessenten hinzu.

1. Wählen Sie im linken Navigationsbereich **[!UICONTROL Ausgehende Workflows]** aus.
1. Wählen Sie auf der Registerkarte **[!UICONTROL Durchsuchen]** **[!UICONTROL + Ausgehenden Workflow erstellen]** in der oberen rechten Ecke.

Admins können den ausgehenden Workflow einem Teamkollegen anstelle des Admins zuweisen. Wählen Sie vor dem Starten des Workflows in der Dropdown-Liste die Option **[!UICONTROL Benutzer zuweisen]** und wählen Sie den zugewiesenen Benutzer aus.

### Definieren des Ziels {#step-1-define-your-goal}

Das Ziel definiert das beabsichtigte Ergebnis und leitet Targeting, Kadenz und E-Mail-Generierung an.

1. Um Ihr eigenes Ziel zu schreiben, wählen Sie **[!UICONTROL Von Grund auf neu beginnen]**, oder wählen Sie **[!UICONTROL Von Vorlage starten]** aus, um eine gespeicherte Vorlage zu verwenden.

1. Select - Eines der **[!UICONTROL empfohlenen Ziele]** wurde für Ihr Unternehmen festgelegt. Jede Empfehlung enthält eine kurze Erklärung, warum sie passt. Um das Ziel auszufüllen, wählen Sie eine Empfehlung aus. Um alle Empfehlungen zu durchsuchen, wählen Sie **[!UICONTROL Alle anzeigen]** oder geben Sie Ihr eigenes Ziel ein. Sie können auch aus der Liste **[!UICONTROL Beliebte Ziele]** auswählen.
1. Mit der Zielgruppenbestimmung fortfahren.

Geben Sie ein spezifisches Ergebnis im Ziel an. Geben Sie beispielsweise `Book a 15-minute discovery call with marketing leaders evaluating campaign automation` anstelle von `Promote campaign automation` ein.

Die KI behält die Zielanforderungen in den generierten Touchpoints exakt bei. Schließen Sie exakte Sätze, erforderliche Anfangs- oder Schlusszeilen, benannte Sitzungen und Datumsangaben oder eine bestimmte Struktur ein, wenn der generierte Inhalt diese beibehalten muss.

### Zielgruppenbestimmungsfilter konfigurieren {#step-2-configure-targeting-filters}

Zielgruppenbestimmungsfilter definieren, welche potenziellen Kunden infrage kommen. Wenn Sie später Interessenten hinzufügen, werden nur die Interessenten in der Auswahlliste angezeigt, die diesen Filtern entsprechen.

Beschreiben Sie die CRM-Leads oder -Kontakte, die Sie erreichen möchten, in einfacher Sprache. Geben Sie beispielsweise `Contacts with open opportunities closing in the next 30 days` ein oder verwenden Sie eine integrierte Beispielaufforderung. [!DNL Adobe Marketo Qualifier] konvertiert die Beschreibung in Filter, die Sie vor dem Speichern überprüfen und bearbeiten können. Wenn ein Teil der Beschreibung nicht in einen Filter konvertiert werden kann, wird er so gekennzeichnet, dass Sie die Bedingung überprüfen können, anstatt sie unwissentlich auszuschließen.

Der Filter-Builder verwendet dasselbe Erlebnis wie [Filter für Marketing-Highlights](prospects.md#filter-by-marketing-highlights) auf der Seite „Interessenten“. Verwenden Sie sie, um Bedingungen hinzuzufügen, zu bearbeiten oder zu löschen.

1. Überprüfen Sie die aus Ihrer Beschreibung generierten Filter oder wählen Sie einen Filter aus, um eine Bedingung manuell hinzuzufügen.
1. Wählen Sie den Operator und geben Sie die Werte für jede Bedingung ein oder wählen Sie sie aus.
1. Bedingungen hinzufügen, bearbeiten oder löschen, um die Audience einzugrenzen.
1. Wählen Sie **[!UICONTROL Leads in der Vorschau anzeigen]** oder **[!UICONTROL Kontakte in der Vorschau anzeigen]**, um zu sehen, welche Interessenten passen.
1. Überprüfen Sie die Vorschau und passen Sie die Filter bei Bedarf an, bevor Sie mit den Touchpoints fortfahren.

Beim Targeting können Aktivitätstyp, Score, Bewertung und andere verfügbare Attribute verwendet werden. Kombinieren Sie Kriterien mit [!DNL AND] oder [!DNL OR] und verwenden Sie Operatoren wie „ist gleich“, „enthält“, „größer als“, „kleiner als“ und „zwischen“.

Jeder Filter aus den **[!UICONTROL Leads]**- und **[!UICONTROL Kontakte]**-Listen kann bei der Zielgruppenbestimmung verwendet werden, einschließlich Konto-, Opportunity-, verknüpften Datensatz- und Zahlenfeldern, Workflow-Status und Kontaktkategorien. Administratoren wählen aus, welche CRM-Felder in der [eingehenden Zuordnung](integrations.md#map-crm-fields-inbound-mapping) gefiltert werden können.

Alle Zielgruppenfilter werden im Workflow gespeichert und beim Hinzufügen von potenziellen Kunden automatisch angewendet. [Vorschläge von Agenten](tasks.md#agent-suggestions) verwenden denselben vollständigen Satz von Filtern, sodass die empfohlenen potenziellen Kunden Ihren Zielgruppenkriterien entsprechen.

### Abrufen von Empfehlungen aus Marketing-Highlights {#automatically-enroll-prospects-from-marketing-highlights}

Ein ausgehender Workflow kann Leads und Aktivitäten aus Marketing-Highlights anhand der Zielgruppenkriterien auswerten. Senden Sie Leads von einer Smart-Trigger- oder Batch-Kampagne mit dem Flussschritt **[!UICONTROL An Marketo Qualifier senden]** in [!DNL Marketo Engage]. Siehe [Einrichten von Marketing-Highlights](marketing-highlights-setup.md).

Wenn die Kriterien übereinstimmen, löst [!DNL Marketo Qualifier] den Besitzer des Leads von Salesforce oder Microsoft Dynamics 365 auf und empfiehlt den Lead nur dem zugewiesenen Vertreter. Leads werden nicht automatisch registriert.

Die Empfehlungen folgen dieser Reihenfolge:

1. Der Repräsentant definiert die Zielgruppenkriterien des Workflows.
1. Ein Lead kommt in den Marketing-Highlights einer intelligenten Marketo Engage-Kampagne an.
1. Marketo Qualifier gleicht den Lead mit dem CRM-Besitzer ab und bewertet den Lead und die Aktivität anhand der zulässigen Workflows des Inhabers.
1. Wenn die Kriterien übereinstimmen, erhält der zugewiesene Besitzer eine Empfehlung in **[!UICONTROL Aufgaben]** > **[!UICONTROL Agentenvorschläge]**.
1. Der zugewiesene Inhaber prüft den empfohlenen Interessenten und generiert E-Mails, genehmigt dann [den Interessenten und registriert ihn](#approve-and-enroll-prospects), bevor die Kontaktaufnahme beginnt.

Wenn bereits ein anderer Mitarbeiter Kontakt mit dem Interessenten aufnimmt, zeigt [!DNL Marketo Qualifier] eine Warnung an, bevor die doppelte Kontaktaufnahme beginnt.

### Konfigurieren von Touchpoints {#step-3-generate-and-review-touchpoints}

Nach der Konfiguration analysiert die KI das Ziel und die Zielgruppenkriterien, definiert die Kadenz und schlägt Inhalte für jeden Touchpoint vor. Die Kadenz kann E-Mail-, Telefonanruf- und LinkedInMail-Schritte umfassen.

Um eine E-Mail während der Workflow-Erstellung zu konfigurieren, öffnen Sie **[!UICONTROL Touchpoints]**, wählen Sie den entsprechenden Schritt in der Sequenz aus und wählen Sie **[!UICONTROL Bearbeiten]** aus. Um einen vorhandenen Workflow zu ändern, öffnen Sie **[!UICONTROL Konfigurationen]** > **[!UICONTROL Ziele und Touchpoints]** und wählen Sie den E-Mail-Schritt aus.

![Touchpoint-Editor mit Betreff, fester Kopie, einem CRM-Token mit Standardtext, einer KI-Anweisung und einem Buchungslink](assets/touchpoint-editor-content.png){width="800" zoomable="yes"}

Mit dem Editor haben Sie die Kontrolle darüber, welche Teile fest bleiben und welche Teile sich bei jedem Interessenten ändern:

| Inhalt | Was passiert bei jedem potenziellen Kunden? |
| --- | --- |
| Fester Text | Deine Worte bleiben wie geschrieben. |
| Personalization-Token | Der ausgewählte CRM- oder Marketo-Feldwert ersetzt das Token oder der Standardtext wird verwendet, wenn der Wert fehlt. |
| Datenfrage | Die Antwort aus den Marketo-Daten des Interessenten wird in die E-Mail eingefügt. |
| KI-Befehl | KI schreibt den markierten Abschnitt anhand Ihrer Anweisungen und des verfügbaren Interessentenkontexts. |
| Buchungslink | Ihr konfigurierter Buchungs-Link wird mit dem von Ihnen gewählten Anzeigetext eingefügt. |

Eine E-Mail ohne KI-Anweisungen ist eine statische E-Mail: Ihr Textkörper behält Ihren Text bei, mit ausgefüllten Personalisierungs-Platzhaltern. Es gibt keine separate statische E-Mail-Einstellung. Ein leeres Thema wird separat behandelt: KI schreibt für jeden Interessenten eine Betreffzeile, selbst wenn Sie den Text selbst geschrieben haben.

Um eine interaktive Erklärung des Editors anzuzeigen, ohne den Inhalt zu ändern, erweitern Sie **[!UICONTROL Die Funktionsweise anzeigen]**.

#### Schreiben Sie Betreff und Text

1. Um Ihren eigenen Betreff zu verwenden, geben Sie ihn in **[!UICONTROL Betreff]** ein.

   Sie können dem Betreff Personalisierungs-Token hinzufügen. Lassen Sie das Feld leer, wenn die KI es für jeden Interessenten schreiben soll.

1. Geben Sie den Textkörper ein, der unverändert bleiben soll.
1. Verwenden Sie die Formatierungssymbolleiste, um Hervorhebungen, Listen, Ausrichtung oder Links anzuwenden.
1. Fügen Sie Personalisierungs-Token, Datenfragen oder von KI geschriebene Abschnitte hinzu, in denen der Inhalt variieren soll.

Die in den [Profileinstellungen](profile-settings.md#email-settings) konfigurierte E-Mail-Signatur wird automatisch angehängt. Vermeiden Sie es, dieselbe Signatur in jeden Touchpoint einzugeben.

#### Einfügen von Personalisierungs-Token und Fallback-Text

Verwenden Sie Token für Werte, die bereits in CRM oder Marketo vorhanden sind, anstatt KI zu bitten, einen Namen, einen Titel oder ein Unternehmen zu erfinden.

1. Platzieren Sie den Cursor an die Stelle, an der der Wert im Betreff oder Text angezeigt werden soll.
1. Select **[!UICONTROL personalisieren]** und dann **[!UICONTROL CRM]** oder **[!UICONTROL Marketo]** auswählen.
1. Suchen oder durchsuchen Sie die verfügbaren Felder und wählen Sie ein Token aus.

   CRM-Felder werden nach Quellobjekt gruppiert, einschließlich **[!UICONTROL Lead]**, **[!UICONTROL Kontakt]** und **[!UICONTROL Konto]**. Überprüfen Sie die Quelle, wenn mehrere Objekte Felder mit demselben Namen enthalten.

1. Geben Sie zum Verarbeiten eines fehlenden Feldwerts Fallback-Text in **[!UICONTROL Standardwert]** ein und wählen Sie **[!UICONTROL Standard hinzufügen]** aus.

   Verwenden Sie beispielsweise `there` als Standard für ein Vorname-Token, sodass die Begrüßung `Hello there,` lautet, wenn der Name fehlt.

   ![Standardwert-Editor für ein CRM-Vorname-Token mit dort als Fallback-Text](assets/touchpoint-token-fallback.png){width="800" zoomable="yes"}

1. Um das Fallback später zu ändern, wählen Sie das eingefügte Token aus, bearbeiten Sie **[!UICONTROL den Standardwert]** und wählen Sie **[!UICONTROL Aktualisieren]** aus.

Sie können auch `/` in den Betreff oder Hauptteil eingeben, um die Token-Einfügung zu öffnen.

Für Leads verwenden Kontakt- und Konto-Token die verknüpften Datensätze des Leads. Verwenden Sie beispielsweise ein Token für die Position des Kontaktvorgangs, um die E-Mail-Adresse eines Leads mit der Rolle des verknüpften Kontakts zu personalisieren. CRM-Token für Felder, die mit einem anderen Datensatz verknüpft sind, fügen den Namen dieses Datensatzes ein, z. B. den Kampagnennamen statt der Kennung.

#### Datenfrage einfügen

Verwenden Sie eine Datenfrage, wenn Sie eine Antwort über die Marketo-Aktivität des Interessenten anstelle eines einzelnen gespeicherten Felds benötigen. Fragen Sie beispielsweise nach dem letzten aussagekräftigen Engagement des Interessenten oder dem letzten besuchten Ereignis.

1. Platzieren Sie den Cursor an die Stelle, an der die Antwort angezeigt werden soll, und wählen Sie **[!UICONTROL Personalisieren]** > **[!UICONTROL Marketo]**.

   ![Personalisierungsmenü von Marketo mit vorgeschlagenen Datenfragen und der Option „Eigene Frage schreiben“](assets/touchpoint-marketo-questions.png){width="800" zoomable="yes"}

1. Select schlägt eine Frage vor, z. B. **[!UICONTROL Zuletzt Interaktion]**, oder wählen Sie **[!UICONTROL Eigene Frage schreiben]** und geben Sie die Frage in den eingefügten Platzhalter ein.
1. Zeigen Sie eine Vorschau des Touchpoints für potenzielle Kunden mit und ohne relevante Aktivität an, bevor Sie die Antwort für die Kontaktaufnahme verwenden.

Halten Sie die umgebende Kopie für die Antwort geeignet. Eine Frage fügt eine Antwort an ihrer Position ein. Verwenden Sie stattdessen eine KI-Anweisung, wenn die KI einen vollständigen Satz oder Absatz schreiben soll.

#### Hinzufügen von KI-geschriebenen Abschnitten

Verwenden Sie KI-Anweisungen nur für die Teile, die für jeden Interessenten geschrieben werden müssen. Bewahren Sie den genehmigten Wortlaut außerhalb der Gebrauchsanweisung auf.

1. Um eine neue Anweisung hinzuzufügen, platzieren Sie den Cursor im Textkörper und wählen Sie **[!UICONTROL Mit KI schreiben]**.
1. Geben Sie in den hervorgehobenen Abschnitt ein, was KI schreiben soll.

   Geben Sie beispielsweise `Write one brief sentence about lead qualification for a software marketing leader. Use no claims about recent activity.` ein.

1. Um vorhandenen Text in eine Anweisung umzuwandeln, wählen Sie diesen Text aus und wählen Sie **[!UICONTROL Mit KI schreiben]**.
1. Zeigen Sie eine Vorschau der E-Mail an, um sowohl den von KI geschriebenen Abschnitt als auch die feste Kopie darum zu überprüfen.

Der Editor zeigt unterhalb des Textkörpers eine Anzahl von Personalisierungs-Token und KI-Anweisungen an. Verwenden Sie die Hervorhebungen und Zahlen, um zu überprüfen, ob der Text, den Sie wörtlich senden möchten, nicht als KI-Anweisung markiert wurde.

Um die freigegebene Schreibanleitung anzupassen, wählen Sie **[!UICONTROL Schreibstil anpassen]** über der Sequenz und öffnen Sie dann **[!UICONTROL E-Mail-Anweisungen]** in den Profileinstellungen. Siehe [E-Mail-Zeichnungskontext](profile-settings.md#email-drafting-context).

#### Buchungs-Link einfügen

Konfigurieren Sie Ihren Buchungs-Link in den [Profileinstellungen](profile-settings.md#calendar-configuration), bevor Sie ihn für die Kontaktaufnahme verwenden.

1. Platzieren Sie den Cursor an der gewünschten Stelle und wählen Sie **[!UICONTROL Buchungslink einfügen]**.
1. Geben Sie unter **[!UICONTROL Anzeigen als]** den Text ein, den der Empfänger sehen soll.

   Geben Sie beispielsweise `Explore lead qualification together` ein, oder lassen Sie es leer, um **[!UICONTROL eine Besprechung buchen]** zu verwenden.

1. Select **[!UICONTROL Bezeichnung hinzufügen]**.

Um den Text später zu ändern, wählen Sie den Platzhalter für den Buchungs-Link aus und aktualisieren Sie seine Beschriftung. Siehe [Meeting-Buchung](#meeting-booking) für das Buchungsverhalten und Tracking.

#### Vorschau einer E-Mail für einen potenziellen Kunden

Zeigen Sie eine Vorschau jedes E-Mail-Touchpoints an, bevor Sie potenzielle Kunden hinzufügen. In der Vorschau wird nur ein Beispiel generiert. Es wird keine E-Mail gesendet und der ausgewählte Interessent wird nicht registriert.

1. Wechseln Sie im E-Mail-Schritt von **[!UICONTROL Bearbeiten]** zu **[!UICONTROL Vorschau]**.
1. Wählen Sie neben **[!UICONTROL An]** **[!UICONTROL Quelle für Interessenten auswählen]**.
1. Wählen Sie **[!UICONTROL Leads]**, **[!UICONTROL Kontakte]**, **[!UICONTROL Personenliste]** oder **[!UICONTROL Marketing-Highlights]** aus und wählen Sie dann einen Interessenten aus.
1. Warten Sie, bis die Vorschau abgeschlossen ist, und überprüfen Sie dann den aufgelösten Betreff und Text.

   Überprüfen Sie den festen Wortlaut, die Token-Werte, den Fallback-Text, die Datenantworten und die von KI geschriebenen Abschnitte. Vergewissern Sie sich auch, dass ein konfigurierter Buchungslink und Ihre Unterschrift wie vorgesehen angezeigt werden.

   ![Abgeschlossene Touchpoint-Vorschau für einen fiktiven potenziellen Kunden mit Fallback-Begrüßung und einem von KI geschriebenen Satz](assets/touchpoint-preview-result.png){width="800" zoomable="yes"}

1. Um das Ergebnis zu verfeinern, kehren Sie zu **[!UICONTROL Bearbeiten]** zurück, ändern Sie den Inhalt und wechseln Sie erneut zu **[!UICONTROL Vorschau]**.
1. Wiederholen Sie den Vorgang mit einigen potenziellen Kunden, einschließlich Interessenten mit fehlenden Feldwerten.

>[!NOTE]
>
>Eine Vorschau ist nicht die endgültige E-Mail, die für die Kontaktaufnahme gespeichert wurde. Abschließende E-Mails werden generiert, wenn Sie Interessenten hinzufügen. Aktualisierte Daten oder Kontext von Interessenten können den Inhalt ändern. Die Vorschau ersetzt nicht [die Überprüfung und Genehmigung der endgültigen E-Mails](#review-and-refine-generated-emails).

#### Touchpoint-Verzögerung festlegen

Wählen Sie unter **[!UICONTROL Senden]** **[!UICONTROL Jetzt]** ohne Wartezeit aus. Um eine Verzögerung hinzuzufügen, wählen Sie **[!UICONTROL Nach]**, geben Sie einen Betrag ein und wählen Sie **[!UICONTROL Tage]**, **[!UICONTROL Stunden]** oder **[!UICONTROL Minuten]**. Die Verzögerung bezieht sich auf die Registrierung für den ersten Touchpoint oder den Abschluss des vorherigen Touchpoints für spätere Schritte. Das Versandfenster des Workflows steuert weiterhin, wann E-Mails gesendet werden können.

#### Kadenz neu erzeugen

Wenn die Kadenz nicht das ist, was Sie möchten, wählen Sie **[!UICONTROL Regenerieren]** und geben Sie eine Verfeinerungsanweisung ein. Beispiel:

* `Use three touchpoints across two weeks`
* `Lead with an executive briefing offer in the first email`
* `Add a nurture touch focused on a relevant case study`

KI schreibt die gesamte Kadenz auf Grundlage Ihrer Anweisungen um. Um einen E-Mail-Touchpoint anzupassen, bearbeiten Sie seinen Inhalt, anstatt die gesamte Kadenz neu zu erzeugen.

#### Wissenszentrum in Eingabeaufforderungen verwenden

Wenn Ihr Unternehmen ein [Playbook für das Wissenszentrum](admin-settings.md#knowledge-center) erstellt hat, verweisen Sie in einer KI-Anweisung darauf. Benennen Sie das Dokument und beschreiben Sie den zu verwendenden Kontext. Geben Sie beispielsweise `Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition` ein.

Wenn Kadenz und Inhalt fertig sind, fahren Sie mit den Einstellungen fort.

Verfeinern und Vorschau des Touchpoint-Inhalts vor dem Generieren von E-Mails potenzieller Kunden Für jeden ausgewählten Interessenten wird dieselbe Vorlage verwendet.

### Konfigurieren der Einstellungen für ausgehende Workflows {#step-4-configure-outbound-workflow-settings}

Der Abschnitt **[!UICONTROL Einstellungen]** steuert, wie der ausgehende Workflow ausgeführt wird.

![Bedienfeld „Einstellungen“](assets/create-workflow-settings.png){width="800" zoomable="yes"}

1. Überprüfen Sie den Namen des **[!UICONTROL ausgehenden Workflows]** und ändern Sie ihn bei Bedarf.
1. Bestätigen Sie in **[!UICONTROL Max. Interessenten pro ausgehendem Workflow]** die maximale Anzahl von Interessenten, die der ausgehende Workflow gleichzeitig verwalten kann.
1. Legen Sie das **[!UICONTROL Sendefenster]** für die Stunden fest, in denen ausgehende E-Mails gesendet werden dürfen.
1. Select : Die Wochentage, an denen E-Mails gesendet werden können. Um Wochenendsendungen zu vermeiden, wählen Sie nur die Wochentage aus, anstatt eine separate Einstellung **[!UICONTROL Wochenenden überspringen]** zu verwenden.
1. Wählen Sie aus, ob der Versand während der aktivsten Stunden jedes Interessenten durchgeführt werden soll.
1. Um Folgekontaktpunkte automatisch zu stoppen, sobald ein Interessent ein Meeting bucht, aktivieren Sie **[!UICONTROL Sitzungsbuchungspause]**.
1. Wählen Sie aus, ob die Zeitzone jedes Interessenten oder die Zeitzone **[!UICONTROL des ausgehenden Workflows]** für den Versandzeitpunkt verwendet werden soll. Wenn Sie die Zeitzone des ausgehenden Workflows verwenden, vergewissern Sie sich, dass sie mit Ihrer Audience übereinstimmt.
1. Behalten Sie unter **[!UICONTROL Berechtigungen]** **[!UICONTROL die Privatsphäre]** bei (Standard) oder wählen Sie **[!UICONTROL Für alle freigegeben]**. Weitere Informationen finden Sie unter [Ausgehenden Workflow freigeben](#share-an-outbound-workflow).
1. Select **[!UICONTROL Speichern und Interessenten hinzufügen]**, um die Ansicht zur Interessentenauswahl zu öffnen.

Um das Sendefenster, die Zeitzone, die Tage, die Folgenachricht und die Abwesenheitsregeln, die Sichtbarkeit und die Vorschlagskadenz auf ihre Standardwerte zurückzusetzen, aktivieren Sie **[!UICONTROL Auf Standardeinstellungen zurücksetzen]**. Der Name des ausgehenden Workflows bleibt unverändert.

Admins konfigurieren die Opt-out-Fußzeile global, was unabhängig von den Einstellungen des ausgehenden Workflows für ausgehende E-Mails gilt. Siehe [Konfigurieren des globalen E-Mail-Opt-outs](integrations.md#configure-global-email-opt-out).

### Interessenten hinzufügen und E-Mail-Generierung starten {#step-5-add-prospects-and-start-email-generation}

Fügen Sie nach dem Speichern Interessenten aus der Auswahlansicht hinzu. Die konfigurierten Zielgruppenfilter werden angewendet.

Sie können Leads auch zu einem vorhandenen ausgehenden Workflow aus einer [Liste der intelligenten Zielgruppen (Beta)](smart-audience.md#add-leads-to-an-outbound-workflow) hinzufügen. Überprüfen Sie die ausgewählten Leads und den ausgewählten Workflow, bevor Sie den Vorgang bestätigen. Das Hinzufügen von Leads ersetzt nicht die unten beschriebenen Schritte zur E-Mail-Überprüfung und -Genehmigung.

1. Überprüfen Sie die Liste.

   Die Zeilen enthalten normalerweise den Namen des Interessenten, das Konto, die E-Mail-Adresse, die Stellenbezeichnung, den Interaktionsstatus und den Status des Interessenten.

1. Filter hier anpassen, wenn Sie die Liste erweitern oder eingrenzen müssen.
1. Interessenten aus Select verwenden die Kontrollkästchen.

   Aktivieren Sie das Kontrollkästchen Alle auswählen , um mehrere Interessenten auszuwählen. Um einen Bereich auszuwählen, wählen Sie einen Interessenten aus, halten Sie dann die Umschalttaste gedrückt und wählen Sie einen anderen aus, um die geeigneten Interessenten in die aktuelle Listenreihenfolge aufzunehmen.

   Ausgewählte Anzahl überprüfen, bevor Sie fortfahren. Sie können die Auswahl einzelner Interessenten aufheben oder die Auswahl aufheben. Ihre Auswahl wird beim Scrollen oder Paging durch dieselbe Liste beibehalten und auf **[!UICONTROL Touchpoints prüfen]** übertragen. Nicht infrage kommende Interessenten sind aus dem angegebenen Grund weiterhin nicht verfügbar.

1. Um mit der Generierung pro Interessent zu beginnen, wählen Sie **[!UICONTROL Weiter: Touchpoints prüfen]**.

KI generiert eine personalisierte E-Mail für jeden ausgewählten Interessenten und E-Mail-Touchpoint. Telefon- und LinkedInMail-Touchpoints bleiben geplante Schritte.

Die Seite **[!UICONTROL Touchpoints prüfen]** zeigt den Fortschritt beim Schreiben, Überprüfen und Bewerten von Entwürfen an. Die **[!UICONTROL Generierungszusammenfassung]** zeigt an, wie viele Entwürfe von Interessenten bereit sind, während der Rest noch geschrieben wird. Das Diagramm wird mit Prüfungen ausgefüllt und die Seite wird automatisch ohne Aktualisierung aktualisiert. Um während der Generierung weiter zu arbeiten, wählen Sie **[!UICONTROL Bei Fertigstellung benachrichtigen]**.

Für jeden Interessenten löst Marketo Qualifier die Personalisierungs-Token und Datenfragen des Touchpoints und generiert alle von KI geschriebenen Abschnitte. KI-Anweisungen können Personen- und Kontodaten, den Interaktionsverlauf und aktuelle Nachrichten verwenden. Fester Text außerhalb dieser Anweisungen bleibt wie geschrieben.

Die generierten E-Mails verwenden alle zusätzlichen Daten, die für einen Interessenten gespeichert wurden, einschließlich [benutzerdefinierter Felder, die mit dem Interessenten importiert wurden](prospects.md#build-your-prospect-list). Daher sind Entwürfe relevanter. Es gibt keine feste Liste unterstützter Felder. Neue oder benutzerdefinierte Felder funktionieren ohne zusätzliche Einrichtung. Die KI verwendet diese Daten, wenn sie relevant sind. Wenn ein Interessent keine zusätzlichen Daten hat, funktioniert die E-Mail-Generierung wie zuvor.

E-Mails können auch in der Sprache des Interessenten generiert werden, mit korrekten Begrüßungen, natürlicher Formulierung und Geschäftston. Zu den unterstützten Sprachen gehören Französisch, Deutsch, Spanisch und mehr.

## Überprüfen und Verfeinern generierter E-Mails

Die Seite **[!UICONTROL Touchpoints prüfen]** hilft Ihnen dabei, Entwürfe zu finden, die Aufmerksamkeit erfordern, bevor Sie eine Kontaktaufnahme genehmigen. [!DNL Marketo Qualifier] prüft generierte Entwürfe und schreibt einen Entwurf, bei dem eine Qualitätsprüfung ausbleibt, automatisch um, und prüft ihn dann erneut. Wenn er immer noch keinen Scheck erhält, wird der Interessent zur Überprüfung gekennzeichnet. Markierte Interessenten können erst dann genehmigt werden und ihre E-Mails werden gesendet, wenn Sie die Entwürfe korrigiert haben oder [Überprüfung überspringen](#skip-review-for-a-flagged-prospect).

1. Um **[!UICONTROL Touchpoints prüfen]** in der Detailansicht des ausgehenden Workflows zu öffnen, wählen Sie **[!UICONTROL Entwürfe prüfen]** im Banner aus.
1. Überprüfen Sie die **[!UICONTROL Generierungszusammenfassung]**. Prozentualer Anteil und Anzahl der potenziellen Kunden, deren Entwürfe bei jeder Prüfung bestanden haben, mit nach Bereitschaft gruppierten potenziellen Kunden.

   ![Generierungszusammenfassung mit Gruppen für Entwurfsbereitschaft und Bewertungen aus fünf Qualitätsprüfungen](assets/review-touchpoints-quality-checks.png){width="800" zoomable="yes"}

1. Um die Liste potenzieller Kundinnen und Kunden zu fokussieren, wählen Sie eine Gruppe aus:

   * **[!UICONTROL Alle Prüfungen bestanden]**: Jeder Entwurf hat alle Qualitätsprüfungen bestanden.
   * **[!UICONTROL Zur Überprüfung markiert]**: Vor dem Senden muss mindestens ein Entwurf überprüft und behoben werden.
   * **[!UICONTROL Nicht generiert]**: Entwürfe konnten nicht geschrieben werden. Wählen Sie den Interessenten aus, um die Gründe dafür anzuzeigen.

1. Um die Touchpoints eines potenziellen Kunden auf der rechten Seite zu laden, wählen Sie dessen Namen in der Liste auf der linken Seite aus. Um zur vollständigen Liste zurückzukehren, wählen Sie **[!UICONTROL Alle Interessenten anzeigen]**.
1. Um die vollständige Betreffzeile und den Hauptteil eines Touchpoints zu lesen, erweitern Sie sie.

### Qualitätsprüfungen überprüfen

Das Diagramm **[!UICONTROL Qualitätsprüfungen]** bewertet Entwürfe bei fünf Prüfungen von 0 bis 100:

* **[!UICONTROL Übereinstimmung der Workflow-Anweisungen]**: Wie gut der Entwurf den Touchpoint-Anweisungen entspricht, wobei die Sachbehauptungen durch die verfügbaren Informationen unterstützt werden.
* **[!UICONTROL Übereinstimmung bei benutzerdefinierten Anweisungen]**: Wie gut der Entwurf Ihren benutzerdefinierten Anweisungen bezüglich Ton, Wortlaut und Schreibstil entspricht.
* **[!UICONTROL Kopierbereitschaft]**: Gibt an, ob Betreff und Textkörper eine fertige Kopie für den Empfänger enthalten, wobei die Personalisierung aufgelöst und internes Material ausgeschlossen wird.
* **[!UICONTROL Natürlicher Schreibstil]**: Gibt an, ob bei dem Entwurf die Programmiersprache und formelhafte Formulierungen vermieden werden.
* **[!UICONTROL Formatierungskorrektur]**: Ob der Entwurf nicht angeforderte EM-Bindestriche und fehlerhafte Listen vermeidet und bei Bedarf korrekt platzierte und formatierte Besprechungslinks enthält.

Vergleichen Sie **[!UICONTROL Alle Interessenten]**, **[!UICONTROL Alle Prüfungen bestanden]** und **[!UICONTROL Zur Überprüfung markiert]**, um herauszufinden, wo Entwürfe bearbeitet werden müssen. Um zu sehen, was ein Scheck misst und wie jede Gruppe bewertete, zeigen Sie auf den Scheck.

Jeder Touchpoint zeigt an, dass **[!UICONTROL alle Prüfungen bestanden haben]** oder **[!UICONTROL erforderliche Änderungen]**. Für markierte Interessenten kennzeichnet ein Banner, wie viele Prüfungen überprüft werden müssen, und enthält Links zu den betroffenen Schritten.

1. Um den betroffenen Touchpoint zu öffnen, wählen Sie den entsprechenden Schritt-Link im Banner aus.
1. Erweitern Sie den Touchpoint mit der Kennzeichnung **[!UICONTROL Bearbeitungen erforderlich]**.
1. Überprüfen Sie unter **[!UICONTROL Argumentation]** das **[!UICONTROL Zitat aus dem Entwurf]**, dem **[!UICONTROL Problem]** und der **[!UICONTROL vorgeschlagenen Korrektur]**.
1. Bearbeiten oder umschreiben Sie den Entwurf und überprüfen Sie dann das Ergebnis, bevor Sie es genehmigen.

### Überprüfung für einen markierten potenziellen Kunden überspringen

Überprüfung nur überspringen, wenn die markierten Entwürfe gelesen wurden und entschieden wurde, dass sie wie geschrieben versendet werden können. Durch Überspringen der Überprüfung werden die markierten Prüfungen überschrieben und der Interessent **[!UICONTROL als genehmigt und versandbereit markiert]**.

1. Select hat den Interessenten markiert und die betroffenen Touchpoints gelesen.
1. Select **[!UICONTROL Überprüfung überspringen]** im Banner.
1. Überprüfen Sie die Bestätigung und bestätigen Sie, dass Sie die Überprüfung überspringen möchten.

Die Aktion wird in der **[!UICONTROL Aktivität]** des Interessenten aufgezeichnet. Um dies rückgängig zu machen, wählen Sie **[!UICONTROL Rückgängig]** in der Bestätigungsnachricht aus.

### Entwürfe für ausgewählte Interessenten neu schreiben

Um Entwürfe für mehrere Interessenten zu ändern, ohne den ausgehenden Workflow neu zu starten, verwenden Sie **[!UICONTROL Umschreiben]**.

1. Wählen Sie in **[!UICONTROL Touchpoints prüfen]** Interessenten mithilfe ihrer Kontrollkästchen aus.
1. Select **[!UICONTROL Neu schreiben]**.
1. Wählen Sie für potenzielle Kunden mit vorhandenen Entwürfen „Alle Touchpoints“ oder „Bestimmte Touchpoints“ aus. Fügen Sie bei Bedarf benutzerdefinierte Anweisungen hinzu, z. B. `Focus on the prospect's recent funding round`.
1. Bestätigen Sie die Neufassung, überprüfen Sie dann die neuen Entwürfe und die Ergebnisse der Qualitätsprüfung.

Für Interessenten in **[!UICONTROL Nicht generiert]** generiert Rewrite Entwürfe für alle Touchpoints mithilfe der Touchpoint-Anweisungen des ausgehenden Workflows. Sie können diese Interessenten zusammen mit Interessenten auswählen, die bereits Entwürfe haben. Ihre Touchpoint-Auswahl und die benutzerdefinierten Anweisungen gelten für bestehende Entwürfe. Die anderen Interessenten erhalten Entwürfe für alle Touchpoints.

Um eine einzelne E-Mail im Editor neu zu schreiben, verwenden Sie stattdessen **[!UICONTROL Mit KI generieren]**.

### Lesen der KI-Argumentation

Für jede generierte E-Mail wird in **[!UICONTROL Argumentation]** erläutert, wie die KI diese Nachricht erstellt hat, einschließlich Signalen, Attributen und Quellen. Überprüfen Sie diese Informationen und validieren Sie die Personalisierung, bevor Sie sie genehmigen.

### E-Mails direkt bearbeiten

Für kleine Formulierungen oder Tonänderungen:

1. Um den Editor zu öffnen, wählen Sie auf dem erweiterten Touchpoint das Symbol **[!UICONTROL Bearbeiten]** aus.
1. Bearbeiten Sie die Betreffzeile oder den Text.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

### E-Mails mit KI verfeinern

Verwenden Sie für strukturelle Änderungen oder Hervorhebungsänderungen **[!UICONTROL Generieren mit KI]**. KI schreibt die E-Mail neu und behält dabei ihren Personalisierungskontext bei.

1. Wählen Sie im E-Mail-Editor **[!UICONTROL Mit KI generieren]**.

1. Geben Sie eine klare Anweisung ein, z. B.:
   * `Make it shorter and more direct. Keep it under 100 words.`
   * `Focus more on the prospect's role and how the solution helps them specifically.`
   * `Change the call-to-action to suggest a 15-minute introductory call instead.`
1. Überprüfen Sie die Revision und bearbeiten Sie sie bei Bedarf.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

>[!TIP]
>
>Verwenden Sie direkte Bearbeitungen für Formulierungs- und Tonänderungen. Verwenden Sie **[!UICONTROL Mit KI generieren]**, um die E-Mail neu zu schreiben.

## Interessenten genehmigen und registrieren

Validierung aktiviert die Kadenz für einen Interessenten. Das System sendet erst dann E-Mails an einen Interessenten, wenn Sie diese validieren und registrieren.

Korrigieren Sie für einen markierten Interessenten die Entwürfe vor der Genehmigung oder verwenden Sie [Überprüfung überspringen](#skip-review-for-a-flagged-prospect), um die markierten Prüfungen zu überschreiben. Durch das Überspringen der Überprüfung wird der Interessent **[!UICONTROL als genehmigt und versandbereit markiert]**.

1. Wählen Sie unter **[!UICONTROL Touchpoints prüfen]** die Interessenten aus, deren E-Mails Sie geprüft haben und die zum Versand bereit sind.

   Verwenden Sie einzelne Kontrollkästchen oder das Kontrollkästchen Alle auswählen . Überprüfen Sie die ausgewählte Anzahl, heben Sie die Auswahl von potenziellen Kunden auf, die Sie nicht genehmigen möchten, oder löschen Sie die Auswahl und beginnen Sie erneut.

1. Wählen Sie **[!UICONTROL Interessenten genehmigen und registrieren]** in der rechten unteren Ecke.

Die Auswahl potenzieller Kundinnen und Kunden genehmigt keine E-Mails und sendet keine Kontaktaufnahme. Die Genehmigungs- und Eignungsanforderungen gelten für die Massenauswahl ebenso wie für einzelne Interessenten.

Genehmigte E-Mails werden entsprechend den ausgewählten Tagen des ausgehenden Workflows, dem Sendefenster, der Option „Aktive Stunden“ und der Zeitzoneneinstellung gesendet. Ein Touchpoint mit null Verzögerung sendet sofort; jeder andere Touchpoint folgt seiner konfigurierten Verzögerung. Interessenten, die auf Genehmigung warten, bleiben in **[!UICONTROL Prüfungs-Touchpoints]** verfügbar, gruppiert unter **[!UICONTROL Alle Prüfungen bestanden]** oder **[!UICONTROL Zur Überprüfung markiert]**. Interessenten ohne Entwürfe werden unter **[!UICONTROL Nicht generiert]** angezeigt.

## Freigeben eines ausgehenden Workflows

Jeder ausgehende Workflow verfügt über eine **[!UICONTROL Einstellung für Berechtigungen]**. Ausgehende Workflows sind standardmäßig **[!UICONTROL privat]**. Um einen ausgehenden Workflow für das Team verfügbar zu machen, kann der Verantwortliche **[!UICONTROL Für alle freigegeben]** auswählen.

>[!CAUTION]
>
>Die Freigabe ist dauerhaft. Nachdem ein ausgehender Workflow auf **[!UICONTROL Für alle freigegeben]** festgelegt wurde, kann er nicht mehr in **[!UICONTROL Privat]** geändert werden.

In einem gemeinsamen ausgehenden Workflow können sich Teammitglieder für ihre eigenen potenziellen Kunden registrieren. Jede Person kann nur die Interessenten verwalten oder pausieren, die sie registriert hat, auch bei der Verwendung von Massenaktionen. Der Eigentümer des ausgehenden Workflows kann allein Einstellungen auf Planebene bearbeiten, z. B. das Versandfenster und die Zeitzone. Diese Einstellungen sind für andere Benutzer schreibgeschützt. Um Touchpoints für einen laufenden ausgehenden Workflow zu ändern, duplizieren Sie ihn und bearbeiten Sie die Kopie.

Wählen Sie bei der Registrierung eines potenziellen Kunden für einen freigegebenen ausgehenden Workflow aus, ob die E-Mail als Workflow-Administrator oder als zugewiesener Vertreter jedes Leads gesendet werden soll.

Verwenden Sie diese Filter, um freigegebene ausgehende Workflows und Ergebnisse fokussiert zu halten:

* Verwenden Sie für **[!UICONTROL Engagierte Interessenten]** und **[!UICONTROL Leistung]** die Option **[!UICONTROL Registriert von]**, um Interessenten nach der Person zu filtern, die sie registriert hat. Der Filter bezieht sich standardmäßig auf die von Ihnen registrierten potenziellen Kunden.
* Verwenden Sie auf der Registerkarte **[!UICONTROL Übersicht]** der Seite „Ausgehende Workflows“ **[!UICONTROL registriert von]**, um die Ergebnisse zu filtern. Siehe [Übersicht über ausgehende Workflows überprüfen](#review-the-outbound-workflows-overview).
* Wählen Sie auf der Registerkarte **[!UICONTROL Durchsuchen]** mithilfe des Freigabefilters **[!UICONTROL Von mir freigegeben]**, **[!UICONTROL Für mich freigegeben]**, **[!UICONTROL Privat]** oder **[!UICONTROL Alle]**.

## KI-Antwortentwürfe überprüfen und senden

Wenn ein Interessent auf eine ausgehende Workflow-E-Mail antwortet, können Sie einen KI-Antwortentwurf aus der Ansicht **[!UICONTROL Interessenten, die an den Workflow beteiligt sind]**, überprüfen, bearbeiten und senden, ohne zu Aufgaben zu wechseln. Wie der Entwurf den Konversationskontext verwendet und welche Nachrichten eine persönliche Antwort benötigen, finden Sie unter [Auf einen Interessenten mit einem Agentenvorschlag antworten](tasks.md#reply-to-a-prospect-with-an-agent-suggestion).

1. Öffnen Sie den ausgehenden Workflow und wählen Sie **[!UICONTROL Interaktive Interessenten]** aus.
1. Select den **[!UICONTROL KI-Antwortentwurf zum Überprüfen]**-Tag neben einem Interessenten.

   Über das Informationssymbol des Tags wird erklärt, dass der Interessent geantwortet hat und ein Entwurf bereit ist. Den Entwurf finden Sie auch unter der E-Mail, die er beantwortet, in den Touchpoints des Interessenten mit der Beschriftung **[!UICONTROL Auf diese E-Mail antworten]**.

1. Lesen Sie die Nachricht des Interessenten, die über der vorgeschlagenen Antwort erscheint.
1. Bearbeiten Sie den Entwurf nach Bedarf.
1. Select **[!UICONTROL Genehmigen und senden]**, um die Antwort zu senden, oder **[!UICONTROL Antwort ablehnen]**, um sie zu verwerfen.

   Nach jeder Aktion wird eine Bestätigung angezeigt.

Um die vollständige E-Mail-Konversation zu öffnen, wählen Sie **[!UICONTROL Thread anzeigen]**.

Jeder Entwurf zeigt seinen Status an: **[!UICONTROL Ausstehende Überprüfung]**, **[!UICONTROL Gesendet]**, **[!UICONTROL Abgelehnt]** oder **[!UICONTROL Abgebrochen]**. Nur der zugewiesene Besitzer des Interessenten kann einen Entwurf genehmigen oder ablehnen. Wenn auf einen Entwurf nicht reagiert werden kann, sind die Schaltflächen nicht verfügbar und eine Meldung erläutert, warum.

## Bearbeitung von Abwesenheitsanfragen

Wenn ein Interessent mit einer Abwesenheitsnachricht antwortet, wird diese automatisch vom ausgehenden Workflow verarbeitet.

* **Automatischer Lebenslauf**: Standardmäßig aktiviert. Wenn die Abwesenheitsantwort ein Rückgabedatum enthält, setzt der ausgehende Workflow die Kadenz an diesem Datum fort. Wenn kein Rückgabedatum angegeben wird, wird der ausgehende Workflow nach einem Puffer für die Wiederaufnahme nach fortgesetzt, den Ihr Team konfigurieren kann.
* **Manuelle Optionen**: Ein Mitarbeiter kann weiterhin **[!UICONTROL Jetzt fortsetzen]** auswählen oder ein bestimmtes Wiederaufnahmedatum planen. Siehe [Vorhandene ausgehende Workflows verwalten](#manage-existing-outbound-workflows).

### Opt-out-Anfragen in Antworten

Wenn ein Interessent anfordert, keine E-Mails mehr zu erhalten, markiert [!DNL Marketo Qualifier] den Interessenten automatisch als abgemeldet. Dieser Status entspricht dem **[!UICONTROL Opt-out]**-Status und -Abzeichen bei Auswahl des Opt-out-Links. Es werden keine weiteren Touchpoints gesendet. Jede konfigurierte CRM-Statusaktualisierung funktioniert wie bei einem Opt-out-Link.

Es zählen nur Löschanfragen. Zum Beispiel wird „Ich bin nicht die richtige Person“ oder „Nicht in diesem Moment“ wie jede andere Antwort gehandhabt und nicht als Opt-out. Es ist keine Einrichtung erforderlich. Antwort-Opt-outs funktionieren zusammen mit dem Opt-out-Link, der in den [Admin-Einstellungen](admin-settings.md#configure-global-email-opt-out) konfiguriert ist.

## Duplizieren eines ausgehenden Workflows

Sie können einen von Ihnen erstellten oder für Sie freigegebenen ausgehenden Workflow duplizieren. Duplizieren Sie sie in der Liste der ausgehenden Workflows der Registerkarte **[!UICONTROL Durchsuchen]** oder in der Detailansicht des Workflows.

Die Kopie enthält das ursprüngliche Ziel, die Zielgruppenbestimmung, Touchpoints und Einstellungen, aber nicht ihre potenziellen Kunden. Die Kopie beginnt als **[!UICONTROL Entwurf]** mit **[!UICONTROL privaten]** Berechtigungen, sodass Sie sie überprüfen und bearbeiten können, bevor Sie potenzielle Kunden hinzufügen oder sie freigeben. Der ursprüngliche Workflow und seine potenziellen Kunden sind davon nicht betroffen.

Um die Touchpoints eines laufenden ausgehenden Workflows zu ändern, duplizieren Sie ihn und bearbeiten Sie die Kopie. Der Kopie Interessenten hinzufügen. Im Original registrierte Interessenten setzen ihren Kadenz ohne Unterbrechung fort. Jeder Workflow hat seine eigenen Ergebnisse in [Ausgehende Leistung](performance.md).

## Verwalten vorhandener ausgehender Workflows

Auf der Seite **[!UICONTROL Ausgehende Workflows]** werden auf der Registerkarte **[!UICONTROL Durchsuchen]** alle ausgehenden Workflows aufgelistet, die für Sie verfügbar sind. Jede Karte zeigt das Ziel, konfigurierte Touchpoints und Leistungsmetriken. Verwenden Sie diese Ansicht, um ausgehende Workflows zu überwachen, Entwürfe zu überprüfen, Interessenten hinzuzufügen oder einen Workflow zu duplizieren.

### Übersicht über ausgehende Workflows

Um Ergebnisse für alle ausgehenden Workflows anzuzeigen, wählen Sie die Registerkarte **[!UICONTROL Übersicht]** auf der Seite **[!UICONTROL Ausgehende Workflows]**.

![Übersicht über ausgehende Workflows mit Löschung des Filters „Registrierung nach“, um unternehmensweite Ergebnisse anzuzeigen](assets/outbound-workflows-overview.png){width="800" zoomable="yes"}

Der Filter **[!UICONTROL Registriert von]** ist standardmäßig für jeden Benutzer, einschließlich Administratoren, verfügbar. Um Ergebnisse für die gesamte Organisation anzuzeigen, löschen Sie den Filter. Verwenden Sie den **[!UICONTROL Zeitraum]**, um das Reporting-Fenster auszuwählen.

Die Übersicht enthält die folgenden Kacheln:

* **[!UICONTROL Aktive Interessenten]**
* **[!UICONTROL E-Mails gesendet]**
* **[!UICONTROL E-Mail wird geöffnet]**
* **[!UICONTROL E-Mail-Klicks]**
* **[!UICONTROL E-Mail-Antworten]**
* **[!UICONTROL Gebuchte Meetings]**

Das Diagramm **[!UICONTROL Aktivität im Zeitverlauf]** zeigt E-Mail-Interaktionen und -Meetings, die über den ausgewählten Zeitraum gebucht wurden. **[!UICONTROL Interaktion mit Interessenten]** zeigt Interaktive, aktive und abgeschlossene Interessenten an.

Die Kacheln, das Diagramm sowie die Zahlen der interaktiven und aktiven Interessenten entsprechen dem Filter **[!UICONTROL Registriert von]** und dem ausgewählten Zeitraum. **[!UICONTROL Abgeschlossene Interessenten]** sind eine Echtzeitzählung und unterliegen nicht diesen Kontrollen.

Für denselben Filter und Zeitraum stimmen **[!UICONTROL Aktive Interessenten]** und **[!UICONTROL Gebuchte Besprechungen]** mit der Registerkarte **[!UICONTROL Übersicht]** in [Ausgehende Leistung](performance.md#overview-tab) überein. Für Besprechungen gebuchte Zählungen zählen Buchungen, die im ausgewählten Zeitraum getätigt wurden, und nicht Interessenten, deren aktueller Status „Besprechung gebucht“ lautet.

## E-Mail-Postausgang

Der [E-Mail-Postausgang](email-outbox.md) listet die in Ihrem Namen gesendeten automatisierten E-Mails und alle Antworten auf.

## Buchung eines Meetings

Auf Ihrer persönlichen Buchungsseite in [!DNL Adobe Marketo Qualifier] können Interessenten die Zeit mit Ihnen planen, indem sie Öffnungszeiten aus Ihrem verbundenen Outlook- oder Google-Kalender verwenden. Die Zeiten werden in der eigenen Zeitzone des Kunden angezeigt.

* **Buchungslinks**: Verbinden Sie Ihren Kalender und legen Sie Ihre Verfügbarkeit in den [Profileinstellungen](profile-settings.md#calendar-configuration) fest. Marketo Qualifier erstellt Ihren Buchungslink und fügt ihn ausgehenden Workflow-E-Mails hinzu. Sie müssen keine Zeitplan-URL erstellen, einfügen oder verwalten.
* **Kadenz-Platzierung**: Marketo Qualifier fügt Ihren Buchungs-Link an relevanten Punkten in einer Kadenz ein. Um sie selbst zu platzieren, wählen Sie **[!UICONTROL Buchungs-Link einfügen]** im Touchpoint-Editor und geben Sie Ihren eigenen Text in **[!UICONTROL Anzeigen als]** ein, oder lassen Sie es leer, um anzuzeigen **[!UICONTROL Meeting buchen]**. Siehe [Buchungslink einfügen](#insert-your-booking-link).
* **Buchungspause**: Wenn ein potenzieller Kunde ein Meeting bucht, beendet **[!UICONTROL die Buchungspause für ein Meeting]** weitere Folgemaßnahmen. Siehe [Schritt 4: Einstellungen für ausgehende Workflows konfigurieren](#step-4-configure-outbound-workflow-settings).

Interessenten geben ihre Daten in einem kurzen Buchungsformular ein und wählen eine verfügbare Zeit aus. Die Formulardetails werden dem Interessenten in Marketo Qualifier gespeichert und an [!DNL Marketo Engage] gesendet. Nach der Buchung erhält der Interessent die in Ihrem Profil konfigurierte Bestätigungs-E-Mail. Sie können der Bestätigung einen Link für eine Microsoft Teams-Besprechung hinzufügen.

Ihr Buchungs-Link funktioniert überall, wo er geteilt wird. Wenn ein potenzieller Kunde Ihre E-Mail weiterleitet und ein Kollege über diesen Link bucht, wird das Meeting mit Ihnen gebucht und für Sie gezählt.

Jede Buchung wird aufgezeichnet und mit dem ausgehenden Workflow und dem dahinter stehenden Repräsentanten verknüpft. In der Liste „Gebuchte Meetings“ sind der Interessent, das Datum und die Uhrzeit der Meetings sowie der Vertreter zusammengefasst. **[!UICONTROL Gebuchte Besprechungen]** auf der Seite [Ausgehende Leistung](performance.md#meetings-booked) verfolgen.

Gebuchte Meetings werden über [Aktivitätssynchronisierung](integrations.md#configure-activity-sync-outbound-mapping) auch für die entsprechende Person in Marketo Engage aufgezeichnet.

## Best Practices für ausgehende Workflows

* **Spezifisches Ziel definieren.** Zielgruppenbestimmung, Kadenz und E-Mails werden alle vom Ziel abgeleitet. Geben Sie das Ergebnis an, das der ausgehende Workflow erreichen soll.
* **Touchpoint-Inhalte vor der Generierung pro Interessent abschließen.** Prüfen Sie, welche Teile fest sind und welche KI-Anweisungen es gibt, bevor Sie Entwürfe erzeugen. Um vorhandene Entwürfe für mehrere Interessenten zu verfeinern, verwenden Sie **[!UICONTROL Umschreiben]**.
* **Vorschau für jeden E-Mail-Touchpoint mit einigen potenziellen Kunden anzeigen.** Überprüfen Sie Token, Fallback-Text und von KI geschriebene Abschnitte, bevor Sie potenzielle Kunden hinzufügen, einschließlich Fällen, in denen Feldwerte oder Aktivitäten fehlen.
* **Argumentation als Qualitätsprüfung verwenden.** Wenn das falsche Signal hervorgehoben wird oder ein relevantes Signal fehlt, bearbeiten Sie die E-Mail oder schreiben Sie die ausgewählten Entwürfe mit klareren Anweisungen neu.
* **Bearbeitungs-Tool der Änderung anpassen.** Verwenden Sie direkte Bearbeitungen für Text und Ton. Verwenden Sie **[!UICONTROL Generieren mit KI]** für die Neustrukturierung oder Umgestaltung.
* **Nur die von Ihnen geprüften Elemente genehmigen.** Erweitern Sie Touchpoints, lesen Sie den Inhalt und verfeinern Sie ihn vor der Registrierung nach Bedarf.
* **Mit gekennzeichneten Entwürfen beginnen.** Select **[!UICONTROL zur Überprüfung markiert]** und verwendet jede **[!UICONTROL empfohlene Fehlerbehebung]**, um Probleme zu beheben. Überprüfung überspringen erst, nachdem die Entwürfe gelesen wurden und entschieden wurde, dass sie wie geschrieben versendet werden können.

>[!MORELIKETHIS]
>
>* [Aufgaben](tasks.md)
>* [Wissenszentrum](admin-settings.md#knowledge-center)
>* [Ausgehende Leistung](performance.md)
