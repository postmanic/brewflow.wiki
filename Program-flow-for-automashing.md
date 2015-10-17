.00. Initialization: this state is entered after the brewing program is started. It remains in this state until the brewer enables the PID controller. In this state, all valves are closed and the pump is off.

.01. Wait for HLT temp.: the brewer has enabled the PID controller and the water in the HLT is heated. The program remains in this state as long as the required temperature has not been reached.

.14. Pump Pre-Fill: The magnetic pump is a non self-priming pump and needs to be filled with water in order to be able to operate. Filling the pump is done in this state: water runs from the HLT into the pump for 1 minute.

.02. Fill MLT: The HLT temperature is OK and the pump is switched on. The MLT is now filled with the pre-set amount of water.

.03. Wait for MLT Temp.: Remain in this state as long as the MLT temperature has not reached the required dough-in temperature.

.15. Add Malt to MLT: This is a manual action for the brewer: the milled grains are added to the water in the MLT, which has now reached the proper temperature. When adding the grains is finished, the brewer can indicate this to the PC-program. This state is executed only once.

.04. Mash timer running: the mash rest timer is started, but has not reached a time-out yet. The program remains in this state as long as the timer is running. If all temperature-time pairs have been executed, a transition is made to the sparging phase (05. Sparge Timer Running). This state controls, together with the states 03. Wait for MLT Temp. and 13. Mash preheat HLT the entire temperature-time trajectory of the mashing process. These states are activated multiple times (dependent of the number of temperatures set) in sequential order.

.13. Mash preheat HLT: the entire mash rest is not finished yet, but the HLT is already preheated to the next temperature (the pump is switched off now to prevent that the MLT is heated as well). When a time-out occurs from the mash rest timer, a transition is made to 03. Mash in progress and the mash-index is increased by 1.

.05. Sparge Timer Running: this state is activated when all temperature-time pairs have been handled. The mashing phase is now finished and sparging is started. Upon entering this state for the first time (coming from state 04. Mash timer running), a transition is made directly to state 06. Pump from MLT to Boil-Kettle. This pumps a part of the wort to the boil kettle. In all other cases this state remains active for a pre-set time (typically 15-20 minutes). If time-out occurs, new fresh water is added from the HLT. A transition to state 09. Empty MLT is made when the number of sparging sessions is equal to the pre-set number of sparging sessions (typically 4-5 times). This means that we are done with the sparging process.

.06. Pump from MLT to Boil. A part of the wort is pumped from the MLT to the boil kettle. When the proper amount of litres has been transferred, a transition is made to state 07. Delay_xSec.

.07. Delay_xSec., this state remains active for only 10 seconds. Its purpose is to let the system rest a little.

.08. Pump from HLT to MLT. In this state, fresh water of 80 °C from the HLT is pumped to the MLT. When the proper amount of litres has been transferred, a transition is made to state 05. Sparging Rest and the sparging index (sp_idx) is increased by 1. Cycling through the states 05 -> 06 -> 07 -> 08 is repeated a couple of times and this is made adjustable in the PC-program.

.09. Empty MLT. If sparging is completed, this state is activated. All wort from the MLT is now pumped into the boil kettle.

.10. Wait for Boil. All wort now sits inside the boil kettle, but it is not boiling yet. Only when it is actually boiling, a transition is made to the state 11. Now Boiling. Since there are no temperature sensors inside the boil kettle, the brewer needs to indicate manually to the PC-program that boiling has indeed started. After the brewer has done this, the transition to the state 11. Now Boiling is made.

.11. Now Boiling. This state is activated when boiling has started, as indicated by the brewer. A boiling timer is started and as long as this timer has not timed-out, the PC-program remains in this state.
    
.12. Boiling finished, prepare Chiller The boiling-timer has timed out and cooling the wort and pumping it into the fermentation bin can commence. When the counterflow chiller (CFC) is ready and cooling water is running through it, the brew can indicate this in the PC-program with another manual action. After this, a transition is made to the state 16. Chill & Pump to Fermentor.

.16. Chill & Pump to Fermentor. The boiling-hot wort is pumped through the counterflow chiller and directly into the fermentation bin. After all wort has been transferred to this bin, the brewer can indicate this with a manual action in the PC-program. A transition is then made to state (17. Finished!).

.17. Finished!. End of the brewday. This state is a dead-lock and does not contain any transitions to other states. If you want to start a new brewing session, you need to restart the entire PC-program.
