
delete from dbo.QUES_COMP_EXTENTION;

delete from dbo.QUES_COMP_INFO;

delete from dbo.RPT_MENTOR_COMMENT;

delete from dbo.RPT_MASTER;

delete from dbo.QUES_OGRAN_ANALYSIS;

delete from dbo.QUES_MASTER;

delete from dbo.QUES_RESULT1;

delete from dbo.QUES_RESULT2;

delete from dbo.QUES_WRITER;

delete from dbo.RPT_FINANCE_COMMENT;


delete from dbo.SC_MENTOR_MAPPIING;

delete from dbo.SC_CAV;

delete from dbo.SC_COMP_MAPPING;

delete from dbo.SC_COMPANY_FINANCE;

delete from dbo.SC_EXPERT_MAPPING;

delete from dbo.SC_FAQ;

delete from dbo.SC_FINANCIAL_INDEX_T;

delete from dbo.SC_MAK;


delete from dbo.SC_MENTORING_FILE_INFO;

delete from dbo.SC_MENTORING_REPORT;

delete from dbo.SC_MENTORING_TR_FILE_INFO;

delete from dbo.SC_MENTORING_TOTAL_REPORT;

delete from dbo.SC_BIZ_WORK;

delete from dbo.SC_NTC;

delete from dbo.SC_QA;

delete from dbo.SC_QCL;

delete from dbo.SC_REQ_DOC_FILE;

delete from dbo.SC_REQ_DOC;

delete from dbo.SC_USR_RESUME;

delete from dbo.SC_COMP_INFO where REG_ID = 'sysadmin';

delete from dbo.SC_USR where LOGIN_ID != 'sysadmin';

delete from dbo.SC_BIZ_TYPE;

