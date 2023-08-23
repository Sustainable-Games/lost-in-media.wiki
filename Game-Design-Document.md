# Game Design Document: Lost in the Media

## Introduction

The theme for Bitsy Jam 76 was _lost media_. Rather than interpret that literally, I thought it might be interesting to create a game that explores how meaning, context, even "truth" can get lost in the media. This isn't a new phenomenon. 
* In the first presidential election after George Washington decided not to seek reelection, the papers of the time were more than happy to post ridiculous assertions about the candidate they opposed that would probably be considered slander today. 
* The Hearst newspapers, famous purveyors of "yellow journalism," encouraged a public outcry after the Maine exploded in the harbor of Havana. The result: the Spanish-American War, which was based on outrage over what was probably an accidental boiler explosion.
* At the beginning of the Vietnam War, the lack of scrutiny of the rationale for the war in the media, even - or maybe especially - by papers that had a reputation for journalistic integrity, was the subject of Noam Chomsky's best-selling book _Manufacturing Consent_.

So, long before we had politicians decrying "fake news" whenever coverage was unfavorable to them, it has been hard to know where the truth is when looking at the media coverage. It's too easy to get "Lost in the Media."

## Goals

The goals for this game are two-fold:
1. My objective as the game developer is to raise awareness of the need for skepticism when being exposed to stories in the media and to learn how to do your own research to evaluate the veracity of claims being made in the media. (And I mean ALL media, not just the "Main-Stream Media" that is a favorite punching bag for one of the major political parties in the US.)
2. The goal for the player is to choose the "correct" story (where correct is the story that historically proved to be the most accurate) from a number of stories collected from various times in US history. I chose US history not because the US is more susceptible to media manipulation (though I'll let you draw your own conclusions about whether Americans are more easily manipulated), but because I need to scope the game somehow.

## Game World

The game world consists of rooms from different time periods that contain artifacts about an event that happened at that time. The player must select the "true" story in order to unlock the exit to the room and allow the player to advance to the next time period.

Due to development time constraints for the game jam, the number of rooms will probably be limited to something like 5 - 7.

## Mechanics

Each room will contain multiple artifacts relevant to the time period. The player will have to use clues from interacting with the artifacts to try to determine which of the artifacts is telling the true story and identify the correct story at the exit to unlock the door. 

To prevent random guessing, there will be a limit to how many times a player can guess incorrectly. There are two options for this mechanic:
1. A global incorrect guess count that will end the game when it reaches a given value (perhaps three).
2. A local incorrect guess count that will send the player back to the earlier level if the trigger value is reached.

Play testing will be needed to determine which approach works better for discouraging repeated guessing at each exit.

## Characters

The only character in this game is the player, represented by a human avatar.

## Story

Need a backstory that explains how the player got into this world and why they need to get out.

## User Interface

Standard Bitsy Interface and interactions with sprites.

## Audio

Would like to find an original open source musical score for the game or, ideally, each level. In other words, have period-appropriate music in each time period.




