## API Documentation

You may read each API's documentation at:

* [CorpWatch](http://api.corpwatch.org/)
* [LittleSis](https://api.littlesis.org/)
* [OpenCorporates](https://api.opencorporates.com/)
* [OpenDuka](http://www.openduka.org/index.php/api/documentation)
* [OpenOil](http://openoil.net/openoil-api/)
* [Poderopedia](http://api.poderopedia.org/)

## API Keys

You may register for an API key for each API at:

* [CorpWatch](http://api.corpwatch.org/register.php)
* [LittleSis](http://api.littlesis.org/register) **required**
* [OpenCorporates](https://opencorporates.com/api_accounts/new)
* [OpenDuka](http://www.openduka.org/index.php/api) **required**
* [OpenOil](http://openoil.net/openoil-api/) **required**
* [Poderopedia](https://poderopedia.3scale.net/login) **required**

## API Terms & Conditions

Please read each API's terms and conditions before using its data:

* [CorpWatch](http://api.corpwatch.org/register.php)
* [CrunchBase](http://data.crunchbase.com/page/accessing-the-dataset) CC-BY-NC 4.0
* [LittleSis](https://api.littlesis.org/documentation#license) CC-BY-SA 3.0 US
* [OpenCorporates](https://opencorporates.com/info/licence) ODbL 1.0
* [OpenDuka](http://www.openduka.org/index.php/faq) CC-BY-NC 3.0
* [OpenOil](http://openoil.net/openoil-api/) CC-BY-SA 4.0
* [Poderopedia](http://www.poderopedia.org/poderopedia/pages/index/20)

## API Parameters

### `/entities`

<table>
  <caption>Parameters supported by APIs</caption>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>CorpWatch</th>
      <th>LittleSis</th>
      <th>OpenCorporates</th>
      <th>OpenDuka</th>
      <th>Poderopedia</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>API key</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>name~=</code></td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>classification</code></td>
      <td></td>
      <td>✔</td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>classification|=</code></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>created_at&gt;=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>founding_date</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>founding_date&gt;=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>founding_date&gt;</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>founding_date&lt;=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>founding_date&lt;</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>dissolution_date</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>dissolution_date&gt;=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>dissolution_date&gt;</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>dissolution_date&lt;=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>dissolution_date&lt;</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>identifiers</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>contact_details</code></td>
      <td>✔</td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>industry_code</code></td>
      <td>✔</td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>industry_code|=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>a:industry_code</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>sector_code</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>substring_match</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>country_code</code></td>
      <td>✔</td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>country_code|=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>subdiv_code</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>year</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>year&gt;=</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>year&lt;=</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>source_type</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>num_children</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>num_parents</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>top_parent_id</code></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>search_all</code></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>jurisdiction_code</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>jurisdiction_code|=</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>current_status</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>inactive</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>branch</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>nonprofit</code></td>
      <td></td>
      <td></td>
      <td>✔</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>entity</code></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td>✔</td>
    </tr>
  </tbody>
</table>

### `/relations`

<table>
  <caption>Parameters supported by APIs</caption>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>OpenCorporates</th>
      <th>OpenOil</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>API key</td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>subject.name~=</code></td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>subject.birth_date</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>subject.birth_date&gt;=</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>subject.birth_date&gt;</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>subject.birth_date&lt;=</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>subject.birth_date&lt;</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>subject.contact_details</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>jurisdiction_code</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>jurisdiction_code|=</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>role</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>inactive</code></td>
      <td>✔</td>
      <td></td>
    </tr>
    <tr>
      <td><code>country_code</code></td>
      <td></td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td></td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td></td>
      <td>✔</td>
    </tr>
  </tbody>
</table>

### `/lists`

<table>
  <caption>Parameters supported by APIs</caption>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>LittleSis</th>
      <th>OpenCorporates</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>API key</td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td>✔</td>
      <td>✔</td>
    </tr>
    <tr>
      <td><code>name~=</code></td>
      <td>✔</td>
      <td>✔</td>
    </tr>
  </tbody>
</table>
