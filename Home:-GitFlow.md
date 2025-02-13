# GitFlow y el comando git merge

## GitFlow
GitFlow es una estrategia de branching que organiza el desarrollo en diferentes ramas:
- `main`: Contiene el código listo para producción.
- `develop`: Es la rama principal de desarrollo.
- `feature/*`: Para el desarrollo de nuevas funcionalidades.
- `release/*`: Para preparar nuevas versiones.
- `hotfix/*`: Para corregir errores críticos en producción.

Si un equipo está desarrollando una aplicación en la nube, **GitFlow** permite:  
- Trabajar en nuevas características en ramas `feature/*` sin afectar `develop`.  
- Preparar lanzamientos en `release/*` antes de desplegarlos.  
- Corregir errores urgentes con `hotfix/*` sin interrumpir el flujo de desarrollo.  

Además, con herramientas como **Jenkins, GitHub Actions o GitLab CI/CD**, se pueden configurar despliegues automáticos basados en las ramas (`release` para staging, `main` para producción).  


Más información: [GitFlow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow)

## Comando: git merge
`git merge` permite combinar cambios de una rama en otra, conservando la historia de commits.

### Ejemplo de uso:
```bash
git checkout main
git pull origin main
git checkout -b nueva-feature
# Se desarrollan cambios en nueva-feature
git add .
git commit -m "Nueva funcionalidad agregada"
git checkout main
git merge nueva-feature
git push origin main

