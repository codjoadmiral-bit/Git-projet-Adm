# Git-projet-Adm
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    #include "medicament.h"
#include <stdio.h>
#include <string.h>
#include <ctype.h>

/* Noms des six categories de medicaments */

const char *NOMS_CATEGORIES[NB_CATEGORIES] = {
    "Antalgiques",
    "Antibiotiques",
    "Antipaludiques",
    "Vitamines",
    "Anti-inflammatoires",
    "Autres"
};


/* =====================================================
   1. CALCUL DE LA CLE DE LUHN
   ===================================================== */

int cip_cle(const char *neuf)
{
    if (neuf == NULL || strlen(neuf) != 9)
        return -1;

    int somme = 0;

    for (int i = 8; i >= 0; i--)
    {
        if (neuf[i] < '0' || neuf[i] > '9')
            return -1;

        int chiffre = neuf[i] - '0';

        if ((8 - i) % 2 == 0)
        {
            chiffre = chiffre * 2;

            if (chiffre > 9)
                chiffre = chiffre - 9;
        }

        somme = somme + chiffre;
    }

    return (10 - somme % 10) % 10;
}


/* =====================================================
   2. VALIDATION DU CODE CIP
   ===================================================== */

int cip_valide(const char *cip)
{
    if (cip == NULL)
        return 0;

    if (strlen(cip) != CIP_LEN)
        return 0;

    for (int i = 0; i < CIP_LEN; i++)
    {
        if (cip[i] < '0' || cip[i] > '9')
            return 0;
    }

    char neuf[10];

    memcpy(neuf, cip, 9);

    neuf[9] = '\0';

    int cle = cip_cle(neuf);

    return cle == cip[9] - '0';
}


/* =====================================================
   3. FONCTION AUXILIAIRE : MESSAGE D'ERREUR
   ===================================================== */

static int erreur(char *msg,
                  size_t taille_msg,
                  const char *texte)
{
    if (msg != NULL && taille_msg > 0)
    {
        snprintf(msg, taille_msg, "%s", texte);
    }

    return 0;
}


/* =====================================================
   4. VERIFICATION D'UNE CHAINE
   ===================================================== */

static int texte_valide(const char *texte, size_t taille)
{
    const char *fin = memchr(texte, '\0', taille);

    return fin != NULL && fin != texte;
}


/* =====================================================
   5. VALIDATION D'UN MEDICAMENT
   ===================================================== */

int medicament_valide(const Medicament *m,
                      char *msg,
                      size_t taille_msg)
{
    if (msg != NULL && taille_msg > 0)
        msg[0] = '\0';

    if (m == NULL)
    {
        return erreur(msg, taille_msg,
                      "Medicament absent");
    }

    /* Verification du CIP */

    if (memchr(m->cip, '\0', sizeof m->cip) == NULL ||
        !cip_valide(m->cip))
    {
        return erreur(msg, taille_msg,
                      "CIP invalide");
    }

    /* Verification du nom */

    if (!texte_valide(m->nom, sizeof m->nom))
    {
        return erreur(msg, taille_msg,
                      "Nom invalide");
    }

    /* Verification du laboratoire */

    if (!texte_valide(m->labo, sizeof m->labo))
    {
        return erreur(msg, taille_msg,
                      "Laboratoire invalide");
    }

    /* Verification de la date de peremption */

    if (m->peremption < PEREMPTION_MIN ||
        m->peremption > PEREMPTION_MAX ||
        m->peremption % 100 < 1 ||
        m->peremption % 100 > 12)
    {
        return erreur(msg, taille_msg,
                      "Date de peremption invalide");
    }

    /* Verification de la categorie */

    if (m->categorie < 0 ||
        m->categorie >= NB_CATEGORIES)
    {
        return erreur(msg, taille_msg,
                      "Categorie invalide");
    }

    /* Verification du stock */

    if (m->stock < 0 ||
        m->stock > STOCK_MAX)
    {
        return erreur(msg, taille_msg,
                      "Stock hors limites");
    }

    /* Verification du seuil */

    if (m->seuil < 0 ||
        m->seuil > STOCK_MAX)
    {
        return erreur(msg, taille_msg,
                      "Seuil hors limites");
    }

    return 1;
}


/* =====================================================
   6. COMPARAISON INSENSIBLE A LA CASSE
   ===================================================== */

int comparer_ci(const char *a, const char *b)
{
    while (*a != '\0' && *b != '\0')
    {
        int x = tolower((unsigned char)*a);
        int y = tolower((unsigned char)*b);

        if (x != y)
            return x - y;

        a++;
        b++;
    }

    return tolower((unsigned char)*a)
         - tolower((unsigned char)*b);
}


/* =====================================================
   7. COMPARAISON PAR NOM
   ===================================================== */

int cmp_nom(const void *a, const void *b)
{
    const Medicament *m1 = a;
    const Medicament *m2 = b;

    return comparer_ci(m1->nom, m2->nom);
}


/* =====================================================
   8. COMPARAISON PAR DATE DE PEREMPTION
   ===================================================== */

int cmp_peremption(const void *a, const void *b)
{
    const Medicament *m1 = a;
    const Medicament *m2 = b;

    if (m1->peremption < m2->peremption)
        return -1;

    if (m1->peremption > m2->peremption)
        return 1;

    return cmp_nom(a, b);
}


/* =====================================================
   9. COMPARAISON PAR LABORATOIRE ET NOM
   ===================================================== */

int cmp_labo_nom(const void *a, const void *b)
{
    const Medicament *m1 = a;
    const Medicament *m2 = b;

    int resultat = comparer_ci(m1->labo, m2->labo);

    if (resultat != 0)
        return resultat;

    return cmp_nom(a, b);
}


/* =====================================================
   10. AFFICHAGE D'UN MEDICAMENT
   ===================================================== */

void medicament_afficher(const Medicament *m)
{
    if (m == NULL)
        return;

    if (m->categorie < 0 ||
        m->categorie >= NB_CATEGORIES)
        return;

    printf("%s | %s | %s | %04d-%02d | %s | "
           "stock %d (seuil %d)%s\n",
           m->cip,
           m->nom,
           m->labo,
           m->peremption / 100,
           m->peremption % 100,
           NOMS_CATEGORIES[m->categorie],
           m->stock,
           m->seuil,
           m->stock < m->seuil ? " !" : "");
}
</body>
</html>
