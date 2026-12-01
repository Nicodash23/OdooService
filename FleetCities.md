# Modulo Fleet Cities

Aggiunge a Fleet una tabella di città e una piccola API JSON con login tramite sessione Odoo.

## Struttura

```text
fleet_cities/
├── __init__.py
├── __manifest__.py
├── controllers/
│   ├── __init__.py
│   └── main.py
├── data/
│   └── city_data.xml
├── models/
│   ├── __init__.py
│   ├── city.py
│   └── fleet_vehicle.py
├── security/
│   └── ir.access.csv
└── views/
    └── city_views.xml
```

## Radice: `fleet_cities/`

I file che fanno riconoscere la cartella come modulo Odoo.

### `__manifest__.py`

La carta d'identità del modulo: nome, versione, licenza, dipendenza da `fleet` ed elenco dei file da caricare. L'ordine in `data` conta: prima i permessi, poi le viste, poi i dati di esempio.

```python
{
    'name': 'Fleet Cities',                     # name shown in the Apps list
    'version': '0.1',                           # module version
    'description': 'Adds a Cities table to Fleet and a small JSON API with Odoo session (cookie) login',
    'license': 'LGPL-3',                        # same license as fleet
    'depends': ['fleet'],                       # fleet must be installed first (Odoo installs it automatically)
    'data': [                                   # files loaded at install/update, in this order
        'security/ir.access.csv',               # who can read/write what
        'views/city_views.xml',                 # backend screens and menu
        'data/city_data.xml',                   # sample rows
    ],
}
```

### `__init__.py`

Il punto di ingresso Python: importa le cartelle `models` e `controllers`. Senza questi import il loro codice non verrebbe caricato.

```python
from . import models        # load the python files in models/
from . import controllers   # load the python files in controllers/
```

## `models/`

La struttura dei dati: ogni classe corrisponde a una tabella del database.

### `models/__init__.py`

Importa i due file dei modelli.

```python
from . import city           # new model fleet.city
from . import fleet_vehicle  # adds city_id to the existing fleet.vehicle
```

### `models/city.py`

Definisce il nuovo modello `fleet.city` (tabella `fleet_city`) con nome obbligatorio, paese, popolazione e `super_secret_field`. Contiene anche il getter e il setter della popolazione; il setter usa `write()`, che controlla i permessi dell'utente.

```python
from odoo import fields, models


class City(models.Model):
    _name = 'fleet.city'           # technical name, the table will be fleet_city
    _description = 'City'          # human readable name of the model
    _order = 'name'                # default sort order

    name = fields.Char(required=True)                     # city name, mandatory
    country_id = fields.Many2one('res.country')           # link to Odoo's countries table
    population = fields.Integer()                         # number of inhabitants
    super_secret_field = fields.Char()

    def get_population(self):
        # getter: return the population of this city
        return self.population

    def set_population(self, value):
        # setter: save a new population, write() checks the user's access rights
        self.write({'population': value})
```

### `models/fleet_vehicle.py`

Estende il modello esistente `fleet.vehicle` con `_inherit`, aggiungendo il campo `city_id`: ogni veicolo può essere collegato a una città.

```python
from odoo import fields, models


class FleetVehicle(models.Model):
    _inherit = 'fleet.vehicle'     # extend the existing fleet model instead of creating a new one
    
    city_id = fields.Many2one('fleet.city')  # new column on fleet_vehicle: the city of the vehicle
```

## `controllers/`

Le rotte HTTP, cioè l'API JSON del modulo.

### `controllers/__init__.py`

Importa `main.py`, così le rotte vengono registrate.

```python
from . import main  # load the API routes
```

### `controllers/main.py`

Contiene tutte le rotte. Il login crea una sessione Odoo tramite cookie; le altre rotte richiedono un utente autenticato (`auth='user'`). Le costanti in alto elencano i campi restituiti e gli ordinamenti ammessi.

| Metodo | Rotta | Cosa fa |
|---|---|---|
| POST | `/fleet_cities/api/login` | Controlla le credenziali e apre la sessione |
| POST | `/fleet_cities/api/logout` | Chiude la sessione |
| GET | `/fleet_cities/api/cities` | Elenca le città, con `country`, `sort` e `direction` opzionali |
| GET | `/fleet_cities/api/cities/<id>` | Restituisce una città, oppure 404 |
| POST | `/fleet_cities/api/cities/<id>/population` | Aggiorna la popolazione di una città |
| GET | `/fleet_cities/api/vehicles` | Elenca i veicoli visibili all'utente |

```python
from odoo import http
from odoo.exceptions import AccessDenied, AccessError
from odoo.http import request
from odoo.http.session import authenticate, logout  # same helpers /web/login and /web/session/logout use

CITY_FIELDS = ['id', 'name', 'country_id', 'population', 'super_secret_field']  # fields the API may return
SORT_FIELDS = {'name': 'name', 'population': 'population', 'country': 'country_id'}  # allowed ?sort= values
VEHICLE_FIELDS = ['id', 'name', 'license_plate', 'city_id']                       # fields returned for vehicles


class CityApi(http.Controller):

    @http.route('/fleet_cities/api/login', type='http', auth='none', methods=['POST'], csrf=False, cors='*')
    def login(self):
        data = request.get_json_data()                   # body: {"login": "...", "password": "..."}
        credential = {'type': 'password', 'login': data.get('login'), 'password': data.get('password')}
        try:
            auth_info = authenticate(request.session, request.env, credential)  # Odoo checks the password and logs the session in
        except AccessDenied:
            return request.make_json_response({'error': 'Wrong login or password'}, status=401)
        # Odoo sends the session_id cookie with this response, the browser sends it back on every next call
        return request.make_json_response({'uid': auth_info['uid']})

    @http.route('/fleet_cities/api/logout', type='http', auth='user', methods=['POST'], csrf=False, cors='*')
    def logout(self):
        logout(request.session)                          # clears the session, the cookie stops working
        return request.make_json_response({'ok': True})

    @http.route('/fleet_cities/api/cities', type='http', auth='user', methods=['GET'], cors='*')
    def list_cities(self, country=None, sort='name', direction='asc'):
        domain = []
        if country:
            domain.append(('country_id.code', '=', country.upper()))         # ?country=IT
        order_field = SORT_FIELDS.get(sort, 'name')                          # unknown values fall back to name
        order_direction = 'desc' if direction == 'desc' else 'asc'
        cities = request.env['fleet.city'].search_read(domain, CITY_FIELDS, order=f'{order_field} {order_direction}')
        return request.make_json_response(cities)

    @http.route('/fleet_cities/api/cities/<int:city_id>', type='http', auth='user', methods=['GET'], cors='*')
    def get_city(self, city_id):
        city = request.env['fleet.city'].browse(city_id).exists()
        if not city:
            return request.make_json_response({'error': 'City not found'}, status=404)
        return request.make_json_response(city.read(CITY_FIELDS)[0])

    @http.route('/fleet_cities/api/cities/<int:city_id>/population', type='http', auth='user', methods=['POST'], csrf=False, cors='*')
    def set_city_population(self, city_id):
        data = request.get_json_data()                   # body: {"population": 123}
        city = request.env['fleet.city'].browse(city_id).exists()
        if not city:
            return request.make_json_response({'error': 'City not found'}, status=404)
        try:
            city.set_population(int(data['population']))  # setter on the model
        except AccessError:
            return request.make_json_response({'error': 'Not allowed'}, status=403)
        return request.make_json_response({'id': city.id, 'population': city.get_population()})

    @http.route('/fleet_cities/api/vehicles', type='http', auth='user', methods=['GET'], cors='*')
    def list_vehicles(self):
        # no sudo: runs as the logged in user, the access rows decide which vehicles come back
        vehicles = request.env['fleet.vehicle'].search_read([], VEHICLE_FIELDS)
        return request.make_json_response(vehicles)
```

## `security/`

I permessi di accesso ai dati.

### `security/ir.access.csv`

Dà agli utenti interni (`base.group_user`) i permessi `crud` su `fleet.city`: creazione, lettura, modifica ed eliminazione. La colonna `domain` è vuota, quindi non ci sono filtri sulle righe.

```csv
id,name,model_id,group_id/id,operation,domain
access_fleet_city_internal,fleet.city internal users,fleet.city,base.group_user,crud,
```

## `views/`

L'interfaccia nel backend di Odoo.

### `views/city_views.xml`

Definisce la vista a lista, la vista form, l'azione che le apre e la voce di menu *Cities* dentro l'app Fleet.

```xml
<odoo>
    <!-- list view: the table of cities -->
    <record id="city_view_list" model="ir.ui.view">
        <field name="name">fleet.city.list</field>
        <field name="model">fleet.city</field>
        <field name="arch" type="xml">
            <list>
                <field name="name"/>
                <field name="country_id"/>
                <field name="population"/>
                <field name="super_secret_field"/>
            </list>
        </field>
    </record>

    <!-- form view: one city -->
    <record id="city_view_form" model="ir.ui.view">
        <field name="name">fleet.city.form</field>
        <field name="model">fleet.city</field>
        <field name="arch" type="xml">
            <form>
                <group>
                    <field name="name"/>
                    <field name="country_id"/>
                    <field name="population"/>
                    <field name="super_secret_field"/>
                </group>
            </form>
        </field>
    </record>

    <!-- action: what opens when the menu is clicked -->
    <record id="city_action" model="ir.actions.act_window">
        <field name="name">Cities</field>
        <field name="res_model">fleet.city</field>
        <field name="view_mode">list,form</field>
    </record>

    <!-- menu entry inside the Fleet app -->
    <menuitem id="city_menu" name="Cities" parent="fleet.menu_root" action="city_action" sequence="50"/>
</odoo>
```

## `data/`

I dati caricati all'installazione e all'aggiornamento del modulo.

### `data/city_data.xml`

Crea sei città di esempio (Italia, Francia, Germania) e un veicolo collegato a Parigi. Non usa `noupdate`, quindi a ogni aggiornamento del modulo i valori scritti qui sovrascrivono le modifiche fatte a questi record.

```xml
<odoo>
    <!-- sample cities, base.it / base.fr / base.de are Odoo's country records -->
    <record id="city_rome" model="fleet.city">
        <field name="name">Rome</field>
        <field name="country_id" ref="base.it"/>
        <field name="population">2749031</field>
        <field name="super_secret_field">Rome secret</field>
    </record>
    <record id="city_milan" model="fleet.city">
        <field name="name">Milan</field>
        <field name="country_id" ref="base.it"/>
        <field name="population">1371498</field>
        <field name="super_secret_field">Milan secret</field>
    </record>
    <record id="city_naples" model="fleet.city">
        <field name="name">Naples</field>
        <field name="country_id" ref="base.it"/>
        <field name="population">909048</field>
        <field name="super_secret_field">Naples secret</field>
    </record>
    <record id="city_paris" model="fleet.city">
        <field name="name">Paris</field>
        <field name="country_id" ref="base.fr"/>
        <field name="population">2102650</field>
        <field name="super_secret_field">Paris secret</field>
    </record>
    <record id="city_lyon" model="fleet.city">
        <field name="name">Lyon</field>
        <field name="country_id" ref="base.fr"/>
        <field name="population">520774</field>
        <field name="super_secret_field">Lyon secret</field>
    </record>
    <record id="city_berlin" model="fleet.city">
        <field name="name">Berlin</field>
        <field name="country_id" ref="base.de"/>
        <field name="population">3685265</field>
        <field name="super_secret_field">Berlin secret</field>
    </record>

    <!-- sample vehicle -->
    <record id="vehicle_other" model="fleet.vehicle">
        <field name="license_plate">BB222BB</field>
        <field name="city_id" ref="city_paris"/>
    </record>
</odoo>
```
