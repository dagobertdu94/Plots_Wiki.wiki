> [!IMPORTANT]  
> Plot definitions are an upcoming feature in the v1.24 update of Plots!
> They aren't available in previous versions.

# Explanation

Plot definitions define the behaviour any plot may use by setting its plot type as the type of the plot.
The simplest plot definition is `plots:standard` which just declares the default behaviour without any special features.
Addon plugins may define more plot definitions that can either add more features or just for compatibility with other plugins that should work together with Plots without interfering with any protection.

# Default plot definitions

Currently there are 6 plot definitions by default:
* plots:standard
* plots:rentable
* plots:public
* plots:sandbox
* plots:hotel (WIP)
* plots:hotel_room (WIP)

## Standard plot definition

The standard plot definition defines the default behaviour that will also be used if no plot definition was set for the given plot type.
It can be set with `plots:standard`.
Standard plots may be sold to other players if the server config also allows this feature.

## Rentable plot definition

The rentable plot definition works like the standard plot definition but it allows the plot to be freed automatically as soon as the rent timer expires.
The rent timer may be extended multiple times, depending on the server config.
It can be set with `plots:rentable`.

> [!WARNING]  
> When the plot is freed, it will clear all plot data and reset it to the state as the plot was created.
> As any containers and houses may still be present, the previous owner will instantly lose access to them if the rent timer expires!

## Public plot definition

The public plot definition disallows any claiming but may allow some activities that would otherwise be blocked in the plot world, like fishing and using boats.
It can be set with `plots:public`.

## Sandbox plot definition

Just like the public plot definition, the sandbox definition disallows claiming.
Additionally it allows any construction and destruction, as any protection is disabled on such plots.
It can be set with `plots:sandbox`.

> [!WARNING]  
> Such plots should be watched to prevent illegal or other abusive behaviour by players!

## Hotel plot definition

> [!IMPORTANT]  
> The Hotel definition is still WIP and may not work as intended yet!

The hotel definition allows the creation of hotel rooms which can then be rented by other players.
The rent from the hotel rooms will be earned by the owner of the hotel plot.
Hotel plots may be sold to other players if the server config also allows this feature.
It can be set with `plots:hotel`.

> [!NOTE]  
> Hotel plots can't be claimed like other plot definitions, they have to be set up as forsale to be claimable.
> Even when the hotel plot isn't owned.

## Hotel Room plot definition

> [!IMPORTANT]  
> The Hotel Room definition is still WIP and may not work as intended yet!

The hotel room definition represents a room on a hotel plot that may be rented by any player.
Except the fact it has to be created on a hotel plot, it works the same as the rentable definition.
It can be set with `plots:hotel_room`.

> [!NOTE]  
> If the corresponding hotel plot is unowned, then any earned rent is instead voided.