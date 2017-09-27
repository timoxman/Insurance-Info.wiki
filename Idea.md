Build an Insurance Policy Administration System (PAS)

This is a system which allows you to run your own insurance company, recording details of the insurance company's clients, the policies that they write and the claims made against those polices. IT also deals with finance, the billing (making requests for monies) and collections(receiving the money), to allow you to control financial comings and goings of your organisation.

There are many suppliers out there including
* Sapiens IDIT
* RDT Landscape
* Salmon
* Websure
* Moore Stephens - Rulebook
* Watchstone/Quindell - Ice Policy
  * Hubio (Telematics provider)
* Guidewire - Insurance Suite
* DXC
  * Xuber 
* Accenture/Duck Creek - suite
* SSP - Pure/Select Insurance
* Majesco
* Fadata - INSIS
* Target (ex Harlosh)

Some old tech, some new, most new stuff is written in Java, C, Oracle or a MS stack. They don't look that nice. Very expensive, hard to configure, hard and expensive to install and hard to expand with new functionality. They rely on software with high licence fees which makes the ongoing (run) costs of the solutions expensive.

Insurance companies normally buy package insurance solutions, to leverage newer technology, share costs with other insurers, because they are not in technology they don't want to build themselves. They are tough customers wanting a lot. Security and a lack of risk (ironic that) are key to their software selection process. Once they have installed a platform they are generally quite tied to that solution, it takes a lot to migrate from one solution to another, a solution often imposes processes, and data requirements which are quite hard to change for larger organisations.

With latest tech (Rails, Angular), can you build quickly an equivalent system, feature rich, beautiful interface, hosted solution, configurable, but not too configurable that its hard to implement? Auto testing, migration of configuration into live. Can it be quicker to build, with a better more modern UI, feature rich (focus on the functionality required just for the sort of insurance we are trying to administer)?

A system built like this would be attractive to smaller insurance companies and MGAs (managing general agents) They would be more receptive to new entrants and more likely to evaluate the offering on functionality, price and 'look and feel' rather than reputation of the company.

Note: [Configuration](https://github.com/timoxman/Insurance-Info/wiki/System#configuration--flexibility) - means the ability to change the functionality of the system without the need for additional development/coding effort. Each individual insurer (and potential client and purchaser of this software) has slightly different needs, its best to try and fulfill these via configuration than lots of bespoke development effort for each insurer. One code base, different configuration for each organisation. The Configuration available maybe as simple as the ability to add an item to a drop down list right through to the ability to do screen painting to allow a different set of data capture to be presented to the user. It would allow a single company to expand their software after it was launched.

[Show it to](https://github.com/timoxman/Insurance-Info/wiki/Show)