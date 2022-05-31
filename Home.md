# Kehitysympäristö

## Visual Studio Code
Avaa repositorio editoriin. Python-kehitys kannattaa tehdä puhtaassa ympäristössä, joka saadaan aikaiseksi luomalla virtuaaliympäristö.

### Virtuaaliympäristö
PyQt:n vaatimat kirjastot kannattaa asentaa virtuaaliympäristöön. Se luodaan seuraavalla komennolla
`python -m venv venv`. Luomisen jälkeen tehdään käyttöönotto `venv\Scipts`-hakemistosta komennolla `.\Activate`.

**Pip**-ohjelmisto kannattaa päivittää ennen koodaamista viimeisimpään versioon komennolla `pip install --upgrade pip`

## PyQt5
**Qt**-sovellusten luominen edellyttää käyttöliittymään ja sovelluksen toimintaan tarvittavien kirjastojen asentamisen. Jos tietokoneeseen on ennestään asennettu **Qt Designer**, riittää, että virtuaaliympäristöön asennetaan **PyQt5**-kirjasto komennolla `pip install pyqt5`

## Qt Designer
Jos tietokoneessa ei ennestään ole Qt Designer -ohjelmaa, PyQt5-kirjasto asennetaan komennolla `pip install pyqt5 pyqt5-tools`, jolloin myös Qt Designer asennetaan. 
