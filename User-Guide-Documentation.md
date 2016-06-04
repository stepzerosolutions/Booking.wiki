## Overview
This documentation describe how to install and implement MageTimeslot booking calendar. Please refer [Developer Documentation](https://github.com/stepzerosolutions/MageTimeslot/wiki/Developer-Documentation) for extend MageTimeslot functions.


## Getting Start
Booking module is ideal for business that carry out timeslot base operations.

Booking module can split in to several sections.


### Variation Types
This is the starting point of your system. Variation type is the basic level entity of your business. 

Example of variation types are

1. If your business is water rides with available functions are rafting, kayaking and hotdogs, then you can have 3 variation types Rafting, Kayaking, and Hotdog

2. If you rent few vehicles 2 cars, 3 vans , 2 motorbikes then you can have 3 variation types Cars, Vans and Motorbikes

3. If you rent out hotel rooms you can have several variation types such as Single Rooms, Double Rooms, Cabins or Caravan Parking


Variation types can be access through admin menu

<code>Admin menu -> Products -> Booking System -> Variation Types</code>


### Variations

Variations determine how many entities you have for particular Variation Type. 

Variations have following options

* Title : Title of the individual variation 
* Units : No of units or seats this variation have
* Variation Type : Variation type this variation belong to
* Is Active : Is this Variation active

Example of variations for above three examples are

1. Raft 1, Raft 2, Raft 3,  Kayak 1, Kayak 3. Where Rafts can have 7 Units and Kayaks can have only 1 or 2 units base on kayak type.

2. Car 1, Car 2, Van 1, Van 2, Van 3, Motorbike 1, Motorbike 2 (Here you can set Units to 1 since you only rent full entity)

3. Single Rooms 1,Single Rooms 2, Double Room, Cabin 1, Cabin 2 (Here to you can set Units to 1 since you only rent full entity)


<code>Admin menu -> Products -> Booking System -> Variations</code>


### Variation Groups

With Variation Groups you can create group of variations 

* Title: Group Title
* Allow Unit booking : Allow full unit booking(Full raft with 8 seats) 
* Variations : Multi Select list of variations

Examples of Variation groups are

1. Create Rafts Group by selection Raft 1, Raft 2, Raft 3. Create Kayaks Group by selecting  Kayak 1, Kayak 3. 

2. Create Cars Group by selecting Car 1, Car 2. Create Vans Group with Van 1, Van 2, Van 3. Create Motorbikes Group by selecting Motorbike 1, Motorbike 2

3. Create Single Rooms Group with Single Rooms 1,Single Rooms 2. Create Double Room with only Double Room. Create Cabins Group by selecting Cabin 1, Cabin 2.

<code>Admin menu -> Products -> Booking System -> Variation Groups</code>


### Variation Groups Options

With Variation Groups you can create time slots available for your activity

* Select Group: Select Variation 
* Bookings Starting Hour : No of units or seats this variation have
* Booking Duration : Variation type this variation belong to
* Allow Multiple Dates : Is this Variation active