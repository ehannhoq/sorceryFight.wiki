Infinity is the first passive technique that [Limitless](Limitless-Technique) users unlock. Infinity stops all projectiles and NPC's from hitting the player. Infinity has a base cursed energy consumption of 1 CE/s, and with each projectile/NPC it stops, the costs increases based on this formula:

$$
\text{Total CE/s} = 
\begin{cases}
2·\text{accumulative damage,} & \text{if accumulative damage} < 200 \\
\frac{1}{100}(\text{accumulative damage}-100)^{2}+300 & \text{if accumulative damage} \geq 200
\end{cases}
$$

### Obtaining
The player unlocks Infinity upon defeating the [Eye of Cthulhu](https://terraria.wiki.gg/wiki/Eye_of_Cthulhu).