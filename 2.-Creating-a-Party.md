To create a party you can call
```
!cbr party
```
This will start a DM conversation between you and the bot to set the party configuration

You can provide the command an argument to use one of the pre-defined party compositions and even better you can use the name of that composition instead of party to automatically create a party with that composition

```
!cbr party drs1
!cbr drs1
```
Both commands with start a party creation process using the DRS1 party composition

---

Currently supported pre-defined compositions are

|Composition|Description|Tank|Healer|Ranged|Melee|Caster|Flex|
|:---------:|:---------:|:--:|:----:|:----:|:---:|:----:|:--:|
|DRS1|Standard DRS Composition|12|12|6|6|6|6|
|DRS2|DRS Composition for reclears|8|12|6|6|6|10|
|DRN|DRN Composition for Speedruns|1|3|3|3|3|11|
|P8|Standard 8 man Party Composition|2|2|0|0|0|4|
|P24|Standard 24 man Party Composition|3|6|0|0|0|15|
