#!/bin/bash
pid=$(ps -ef | grep TEXT | grep SurvivorRatio | awk '{print $2}')
cat /proc/$pid/environ | tr '\0' '\n'