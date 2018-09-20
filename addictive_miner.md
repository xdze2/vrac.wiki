- a building cost 100 stones
- basic miner mines 1 stone per click
- improvements:
   - hydraulic hammer: +2 stones per click, cost 20 stones
   - Wheelbarrow: +1 stone per click, cost 5 stones
   - Excavator: +40 stone per click, cost 100 stones
   - an equipment: improvement (i), cost (c)


```
    stones += eff_miner * nbr_clicks
    stones_buy += (eff_miner+i) * nbr_clicks - c

    eff_miner * nbr_clicks_roi = (eff_miner+i) * nbr_clicks_roi - c
    nbr_clicks_roi*[ eff_miner - (eff_miner+i) ] =  c
    nbr_clicks_roi =  c / [ eff_miner - (eff_miner+i) ]
    nbr_clicks_roi =  c / i

    stones_roi = eff_miner * cost / i
```