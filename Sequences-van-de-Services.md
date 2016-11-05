# Sequences van de Services 

### HeaduserService
getHeadUser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/new%2520sequence%2520diagrams/Sequence_getHeadUser2.png)

De methode getHeadUser() uit de class HeadUserService roept de methode getHeadUser() van HeaduserDAO op. De methode uit de DAO vraagt alle Headusers uit de database op en geeft een ResultSet terug. Om deze ResultSet om te zetten in een Headuser-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToHeadUser). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van Icon en Headuser om er opnieuw objecten van te maken.

isAuthenticatedHeaduser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%20sequence%20diagrams/HeaduserService/Sequence_HeaduserService_isAuthenticatedHeaduser.png)

Controleert of er een headuser bestaat met het megegeven e-mailadres en wachtwoord.

editPassword()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_Headuser_editPassword().png)

De methode editPassword() uit de class HeadUserService roept de methode editPassword() van HeaduserDAO op. Als parameter wordt een String password meegegeven om het wachtwoord die in de database zit te overschrijven met het nieuwe (meegegeven) wachtwoord.

### UserService

addUser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_addUser().png)

De methode addUser() uit de class UserService roept de methode addUser() van UserDAO op. Als parameter geven we bij de Service een User op, waarvan de nickname en balance opgehaald worden en in een variabele gestopt worden om die te kunnen meegeven in de methode addUser() van de UserDAO.

editUser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_editUser().png)

De methode editUser() uit de class UserService roept de methode editUser() van UserDAO op. Als parameter geven we bij de Service een User op, waarvan de nickname en balance opgehaald worden en in een variabele gestopt worden om die te kunnen meegeven in de methode editUser() van de UserDAO.
Verder worden de methodes getIconName() en getIdByIconName opgeroepen van de IconService om een iconId terug te krijgen om mee te geven als parameter bij editUser() van de UserDAO.

removeUser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_removeUser().png)

De methode removeUser() uit de class UserService roept de methode removeUser() van UserDAO op. Als parameter geven we de nickname van de User op. 

getUsers()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_getUsers().png)

De methode getUsers() uit de class UserService roept de methode getUsers() van UserDAO op. De methode uit de DAO vraagt alle Users uit de database op en geeft een ResultSet terug. Om deze ResultSet om te zetten in een Headuser-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToUserList). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van Icon en User om er opnieuw objecten van te maken. Alle User-objecten worden daarna toegevoegd aan een List.

getUsersExcludingHeadUser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_getUsersExcludingHeadUser().png)

Zelfde methode als getUsers(), behalve dat in deze lijst geen Headusers zullen voorkomen.

getUserByNickname()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_getUserByNickname().png)

De methode getUserByNickname() uit de class UserService roept de methode getUserByNickname () van UserDAO op. De methode uit de DAO vraagt de gegevens van de User uit de database op waarvan de nickname dezelfde is als de meegegeven String nickname en geeft een ResultSet terug. Om deze ResultSet om te zetten in een User-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToUser). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van Icon en User om er opnieuw objecten van te maken.

getUserIdByNickname()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_UserService_getUserIdByNickname().png)

Zelfde als vorige methode, behalve dat de Conversion nu ConvertResultSetToInt is i.p.v. ConvertResultSetToUser.

### IconService

addIcon()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_IconService_addIcon().png)

De methode addIcon() uit de class IconService roept de methode addIcon () van IconDAO op. Als parameters worden de naam en het pad van de icon meegeven, die deze uiteindelijk zal toevoegen aan de tabel icon.

getIconByName()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%2520sequence%2520diagrams/Sequence_IconService_getIconByName().png)

De methode getIconByName() uit de class IconService roept de methode getIconByName() van IconDAO op. De methode uit de DAO vraagt de gegevens van de Icon uit de database op waarvan de iconname dezelfde is als de meegegeven String iconname en geeft een ResultSet terug. Om deze ResultSet om te zetten in een Icon-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToIcon). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van Icon om er opnieuw een object van te maken.

getIconIdByIconName()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%2520sequence%2520diagrams/Sequence_IconService_getIdByIconName().png)

Zelfde als vorige methode, behalve dat de Conversion nu ConvertResultSetToInt is i.p.v. ConvertResultSetToIcon.

getIcons()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/Services/Sequence_IconService_getIcons().png)

De methode getIcons() uit de class IconService roept de methode getIcons() van IconDAO op. De methode uit de DAO vraagt alle Icons uit de database op en geeft een ResultSet terug. Om deze ResultSet om te zetten in een Icon-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToListIcons). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van Icon om er opnieuw objecten van te maken.  Alle Icon-objecten worden daarna toegevoegd aan een List.

### HistoryService

getAllHistory()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%2520sequence%2520diagrams/Sequence_HistoryService_getAllHistory().png)

De methode getAllHistory() uit de class HistoryService roept de methode getAllHistory() van HistoryDAO op. De methode uit de DAO vraagt alle History uit de database op en geeft een ResultSet terug. Om deze ResultSet om te zetten in een History-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToHistoryList). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van History om er opnieuw objecten van te maken.  Alle History-objecten worden daarna toegevoegd aan een List.

addHistory()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%20sequence%20diagrams/HistoryService/Sequence_HistoryService_addHistory.png)

De methode addHistory() uit de class HistoryService roept de methode addHistory() van HistoryDAO op. Als parameter geven we bij de Service een History-object op.

getHistoryByUser()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%20sequence%20diagrams/HistoryService/Sequence_HistoryService_getHistoryByUser.png)

De methode getHistoryByDate () uit de class HistoryService roept de methode getHistoryByDate () van HistoryDAO op. De methode uit de DAO vraagt alle Hisory uit de database op van een bepaalde gebruiker en geeft een ResultSet terug. Om deze ResultSet om te zetten in een History-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToHistoryList). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van History, Icon en User om er opnieuw objecten van te maken.  Alle History-objecten worden daarna toegevoegd aan een List.

getHistoryByDate()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%20sequence%20diagrams/HistoryService/Sequence_HistoryService_getHistoryByDate.png)

De methode getHistoryByDate () uit de class HistoryService roept de methode getHistoryByDate () van HistoryDAO op. De methode uit de DAO vraagt alle Hisory uit de database op, waarbij de datum gelijk is aan de meegegeven datum als parameter en geeft een ResultSet terug. Om deze ResultSet om te zetten in een History-object wordt deze geconverteerd d.m.v. de Conversion class (ConvertResultSetToHistoryList). De waarden uit de ResultSet worden in variabelen gestopt die dan uiteindelijk meegegeven worden in de constructor van History, Icon en User om er opnieuw objecten van te maken.  Alle History-objecten worden daarna toegevoegd aan een List.

### GameService

addGame()

![](https://github.com/WouterSerryn/Blackjack/blob/master/Images/last%20sequence%20diagrams/GameService/Sequence_GameService_addGame.png)

Voegt een nieuwe game toe aan de database met de datum uit het game-object.
