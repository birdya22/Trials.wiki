_**NOTE**_: Added 'step' to the list of types.


You can nest scenarios inside each other. The nested scenarios inherit the context or call from its ancestor scenarios. All the scenarios in a particular tree have to be of the same type ([matching](https://github.com/xspec/xspec/wiki/Writing-Scenarios#matching-scenarios), [function](https://github.com/xspec/xspec/wiki/Writing-Scenarios#function-scenarios), [named template](https://github.com/xspec/xspec/wiki/Writing-Scenarios#named-template-scenarios) or [step](https://github.com/xspec/xspec/wiki/Writing-Scenarios-for-XProc#xcall)). Usually only the lowest level of the scenarios will contain any expectations.

