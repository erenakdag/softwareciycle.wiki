DECLARE
   ERRBUF    VARCHAR2 (200);
   RETCODE   VARCHAR2 (200);
   ORG_ID    NUMBER;
   TEMP_ID   NUMBER;
   p_set     NUMBER;
   p_product   VARCHAR2 (3);
   
   cursor c1 is 
   
    SELECT   organization_id, organization_name
      FROM   org_organization_definitions
     WHERE       (organization_name LIKE 'Lac%' OR organization_name LIKE 'Occ%')
             AND Organization_id IN (SELECT   mt.organization_id
                                       FROM   mtl_parameters mt
                                      WHERE   NVL (attribute8, 'N') = 'Y')
             AND disable_date IS NULL
             AND operating_unit IN (142, 4726)
             AND organization_id NOT IN (5431);
BEGIN
   ERRBUF := NULL;
   RETCODE := NULL;
   ORG_ID := 4730;                                                       --:o;
   TEMP_ID := 87;                                                        --:t;
   p_product := '001';                                                 --:marka;
   p_set := :p_set;

   FOR r1 IN c1 LOOP
   
      APPS.XXER_KALEM_ACMA_prg (ERRBUF,
                                RETCODE,
                                r1.organization_id,
                                TEMP_ID,
                                p_set,
                                p_product);

      INSERT INTO mtl_system_items_interface
         SELECT   *
           FROM   xxer.xxer_system_items_interface
          WHERE   organization_id = r1.organization_id
          and set_process_id = p_Set;

      UPDATE   mtl_system_items_interface
         SET   set_process_id = r1.organization_id
       WHERE   organization_id = r1.organization_id
               AND set_process_id = p_set;

      XXER_Kalemleri_Ice_Aktar (r1.organization_id, 1); --- Item Open Concurrent

      DELETE   xxer.xxer_system_items_interface -- Custom Table
       WHERE   organization_id = r1.organization_id AND set_process_id = p_Set;
      COMMIT;  
   END LOOP;
END;