# Data-structure-program-12
#include <stdio.h>
#include <string.h>
#define MAX 10
Int main() {
 Char songs[MAX][30];
 Int n = 3, I;
 Strcpy(songs[0], “Song A”);
 Strcpy(songs[1], “Song B”);
 Strcpy(songs[2], “Song C”);
 Printf(“Playlist:\n”);
 For(I = 0; I < n; i++) {
 Printf(“%s\n”, songs[i]);
 }
 Printf(“\nAdding new 
song…\n”);
 Strcpy(songs[n], “Song D”);
 N++;
 Printf(“Updated 
Playlist:\n”);
 For(I = 0; I < n; i++) {
 Printf(“%s\n”, songs[i]);
 }
 Return 0;
}Playlist:
Song A
Song B
Song C
Adding new song…
Updated Playlist:
Song A
Song B
Song C
Song D
