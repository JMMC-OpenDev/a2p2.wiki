<style>
img .maxH { max-height:50%; }
</style>

ASPRO2 & A2P2 Tutorial
======================

## Prerequisites

* Install or launch [ASPRO2](http://www.jmmc.fr/aspro), see [ASPRO2 documentation](http://www.jmmc.fr/twiki/bin/view/Jmmc/Software/JmmcAspro2) for more details

* Install [A2P2](https://github.com/JMMC-OpenDev/a2p2/blob/master/README.rst#installation) from `PyPI`_ (recommended) using pip:
   ``pip install --upgrade [--user] a2p2``

* Download the [ASPRO2 sample file](https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/Aspro2_sample_AO_on_SiriusB.asprox)

## Prepare your observation in ASPRO2
* Start ASPRO2 using Java Web Start (``javaws``) or using the downloaded Aspro2-x.y.z.jar file, see [Up-to-date instructions](http://jmmc.fr/~swmgr/Aspro2/)
* Define your setup (interferometer, period, configuration, instrument setup...)
* Define your targets (SCIENCE, CALIBRATORS) and optionally their ancillary stars (AO, FT, GUIDE stars) using the Target Editor:

<img alt="Aspro2 Target Group AO" src="https://github.com/JMMC-OpenDev/a2p2/blob/master/doc/tutorial/Aspro2-GroupAO.png"/>

Notes:
* to mark a target as AO / FT / GUIDE stars, just select it and either click on the corresponding Group(s) (AO star, FT star, Guide star) or use Drag & Drop from the tree on the left (SCIENCE / CALIBRATOR targets) to the Group in the tree on the middle (Target groups with their associated targets)
* to associate an AO / FT / GUIDE star to your SCIENCE / CALIBRATOR targets, use Drag & Drop from the AO / FT / Guide star to the corresponding SCIENCE / CALIBRATOR target


For example, you can ``Load Observation`` the following [sample file](https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/Aspro2_sample_AO_on_SiriusB.asprox), that illustrates Sirius B observed using Sirius A as its AO star:

<img alt="Aspro2 sample AO" src="https://github.com/JMMC-OpenDev/a2p2/blob/master/doc/tutorial/Aspro2-GroupAO-status.png"/>


Note: the Status messages gives observation details (AO in use with the proper AO target).


## Start A2P2
Just type ``a2p2`` and the A2P2 GUI should be displayed:

<img alt="A2P2 started" src="https://github.com/JMMC-OpenDev/a2p2/blob/master/doc/tutorial/A2P2_1_start.png"/>

At startup, A2P2 will connect to ASPRO2 SAMP Hub (interoperability enabled). It is indicated in the bottom right corner by 'SAMP: connected'.


## Send OB from ASPRO2 to A2P2
In ASPRO2, select the target you want to send to A2P2 (SCIENCE or CALIBRATOR stars) and use the `Send Obs. block(s) to A2p2` action in the `Interop` menu to let ASPRO 2 send a message to A2P2 with all your target information (OB):

<img alt="ASPRO2 send OB" src="https://github.com/JMMC-OpenDev/a2p2/blob/master/doc/tutorial/Aspro2-a2p2-SendOB.png"/>


## A2P2 Login

<img alt="A2P2 login" src="https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/A2P2_2_login.png"/>


## A2P2 VLTI: Select Instrument & folder

<img alt="A2P2 select instrument" src="https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/A2P2_3_vlti_select_instrument.png"/>

<img alt="A2P2 select instrument folder" src="https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/A2P2_4_vlti_select_instrument_folder.png"/>


## Send OB (2nd attempt)

2 cases:
* P2 Error:

<img class="maxH" alt="P2 error" src="https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/A2P2_5_Error_P2.png"/>

* P2 submitted:

<img class="maxH" alt="P2 submitted" src="https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/A2P2_6_Info_P2_submitted.png" style="max-height:100%"/>


## A2P2 Log

<img alt="A2P2 log" src="https://github.com/JMMC-OpenDev/a2p2/raw/master/doc/tutorial/A2P2_7_log.png"/>


## P2 Web UI

<img alt="P2 UI" src="https://github.com/JMMC-OpenDev/a2p2/blob/master/doc/tutorial/ESO_P2UI_gravity_OB.png"/>





