# Classe CountriesAdapter
A classe `CountriesAdapter` pode ser utilizada para se instanciar uma lista de países que será apresentada como uma `ListView` no dispositivo Android.
Para se criar uma lista de países, basta instanciar um vetor de Países (`Country`) com o modificador `final` e então adicionar este vetor à instância de `CountriesAdapter` criada previamente, como segue no código abaixo:

    final Country[] countries = new Country[] {
        new Country("Argentina", "ARGENTINA"),
        new Country("Bélgica", "BELGIUM"),
        new Country("Brazil", "BRAZIL"),
        new Country("Croácia", "CROATIA"),
        new Country("Dinamarca", "DENMARK"),
        new Country("Estados Unidos", "UNITED_STATES")
    };

    CountriesAdapter cowntriesAdapter = new CountriesAdapter(this, android.R.layout.simple_spinner_dropdown_item, countries);