_**NOTE**_: Added 'step' to the list of types.


You can nest scenarios inside each other. The nested scenarios inherit the context or call from their ancestor scenarios. All the scenarios in a particular tree have to be of the same type ([matching](Writing-Scenarios#matching-scenarios), [function](Writing-Scenarios#function-scenarios), [named template](Writing-Scenarios#named-template-scenarios) or [step](Writing-Scenarios-for-XProc#xcall)). Usually only the lowest level of the scenarios will contain any expectations.

