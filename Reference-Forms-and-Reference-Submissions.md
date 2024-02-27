# To activate the feature

The account that you are using must have the SHOW_LINK_INSTANCE_REFERENCE feature activated. You can add that through the admin (in the middle term, this should become a module).  

![CleanShot 2024-01-09 at 12 54 43@2x](https://github.com/BLSQ/iaso/assets/185797/b9cfa909-4fed-4283-9f67-af50c4ecd290)

You then need to set up which forms are the reference forms for an org unit type. It's done here:

![CleanShot 2024-01-09 at 12 59 17@2x](https://github.com/BLSQ/iaso/assets/185797/7c40572b-a9a8-4aa4-9125-1ecf77adf539)

# Where is the feature?

## In the list of submissions of a form that is a reference form

![image](https://github.com/BLSQ/iaso/assets/185797/de4e8a45-e97e-4a77-9e9a-14f5df9e048b)

## In the detail of a submission for a form that is a reference form

![CleanShot 2024-01-09 at 13 05 49@2x](https://github.com/BLSQ/iaso/assets/185797/dc9d2f8c-08eb-460f-ae96-10ca90eacb68)

## In the detail of an org unit that has reference submissions linked

![CleanShot 2024-01-09 at 13 07 44@2x](https://github.com/BLSQ/iaso/assets/185797/5ed2d142-9795-472b-9dae-76928c2b2975)

## On mobile
With a version released after mid January 2024 and the correct feature flags activated for the mobile app: 
![CleanShot 2024-01-09 at 13 14 59@2x](https://github.com/BLSQ/iaso/assets/185797/10c1b0cf-12a5-4967-a3a4-a4ac75b026c5)

![Screenshot_2024-01-09-13-11-09-869_com bluesquarehub iaso](https://github.com/BLSQ/iaso/assets/185797/f89ca3ab-0826-4a26-823e-c6526d0afbac)

## Automatic creation of change request on upload of a submission for the reference form

You have to set the field `change_request_mode` to CR_MODE_IF_REFERENCE_FORM on a form to turn on automatic creation of a change request on upload of a submission for that reference form. 

This is best used in microplanning settings, where submissions from the planning can then create change requests that are then subject to validation and possibly payments
