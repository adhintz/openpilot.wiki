# OpenPilot on Chrysler, Jeep, or Dodge


### Cars currently supported by my version of OpenPilot 
* Chrysler Pacifica 2017 Hybrid
* Chrysler Pacifica 2018 (Hybrid and non-Hybrid)
* Jeep Grand Cherokee 2018

If your Chrysler, Jeep, Dodge, Abarth, Alfa Romeo, Fiat, Lancia, Maserati, or Ram Truck isn't listed, then it might take a bit of work to support, but it might be feasible. To see if it's feasible, first verify that your car has Lane-Keeping Assist (LKAS) where it will move the steering wheel if it detects you drifting out of your lane at highway speeds. Secondly, take off the plastic by the rear-view mirror that covers the lane-keeping computer and verify that it [looks somewhat like this](https://photos.google.com/share/AF1QipN8Grc37lA03MmEUZDf_swVAaIRyTSglYDgq3GD-Xcd7wO7H62ZlaUXQCDNW5XB0A/photo/AF1QipOe3ChYkqluuduYxtvSjOj4YLNwMwjHR4o0UVa6?key=MWFTVDlPYmw3RUFqcmFpVTZibnBqWEJtejFlTV9R) and [has a mini50 connector](https://photos.google.com/share/AF1QipN8Grc37lA03MmEUZDf_swVAaIRyTSglYDgq3GD-Xcd7wO7H62ZlaUXQCDNW5XB0A/photo/AF1QipPGQ39F220ia2GDe_7TMW9xSK3oBUk2rRM5_xrk?key=MWFTVDlPYmw3RUFqcmFpVTZibnBqWEJtejFlTV9R).

### Necessary Hardware

You'll need these to run OpenPilot:
* EON which [you can buy from Comma's store here.](https://comma.ai/shop/products/eon-gold-dashcam-devkit/?ref=11)
* Panda, either grey or white is fine, [you can buy a Panda from Comma's store here.](https://comma.ai/shop/products/panda-obd-ii-dongle/?ref=11)
* custom Giraffe. The Giraffes on the Comma store will not work on your car. You can email me at drew@overt.org and I'll mail you one, probably for free.  Alternatively, if you're familiar with electronics and can solder, you can [follow my guide here for building one.](https://github.com/adhintz/neo/tree/master/giraffe/chrysler) 