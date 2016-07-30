_[This is a draft version. The content may change without prior notice before our final announcement. Check out at our Slack channel for latest information.]_


The chart shows how we handle the fund in the ICO period, in different conditions.

[[https://github.com/hongcoin/DO/blob/master/images/ICO_illustration.png|ICO Illustration]]

There will be initial 30 days of the ICO period. The solid red line indicates the condition when the fund is locked. 

Case A: If the fund reaches `maxTarget`, the fund is immediately locked.

Case B: When day 30 ends, if the fund exceeds `minTarget` but not reaches `maxTarget`, the fund is immediately locked.

After day 30: If the fund does not reach `minTarget`, ICO period extends for 30 more days.

Case C: When day 60 ends, if the fund exceeds `minTarget` but not reaches `maxTarget`, the fund is immediately locked.

Case D: When day 60 ends, if the fund does not reach `minTarget`, the fund will not be locked, and token holders can claim their ether back. (Project ends)
