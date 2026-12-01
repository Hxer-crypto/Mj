# Como colocar no GitHub

```bash
cd moonwalk-challenge
git init
git add .
git commit -m "Initial project"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/moonwalk-challenge.git
git push -u origin main
```

## Commits sugeridos (um por etapa, na ordem)
1. Initial project  2. Add Pygame window  3. Add player  4. Add player animation
5. Add stage background  6. Add obstacles  7. Add collectibles  8. Add collision system
9. Add score  10. Add lives  11. Add phases  12. Add menu  13. Add pause  14. Add game over
15. Add victory screen  16. Add audio  17. Add particles  18. Add settings  19. Fix bugs  20. Final version

Dica: use `git add arquivo` + `git commit -m "..."` a cada etapa concluída; o histórico mostra o seu processo.
O `highscore.json` está no `.gitignore` (é dado local de cada jogador).
