#header

    IEnumerator GetXmlInfo(string path)
    {
        WWW www = new WWW(path);
        yield return www;
        if(!string.IsNullOrEmpty(www.error))
        {
            Debug.Log(www.error);
        }
        else
        {
            XmlDocument xml = new XmlDocument();
            xml.LoadXml(www.text);
            XmlNode nodeParent = xml.SelectSingleNode("root");
            //XmlNodeList node = xml.SelectSingleNode("root").ChildNodes;
            
            Debug.Log("nodeParent.ChildNodes.Count:  " + nodeParent.ChildNodes.Count);
            for (int i = 0; i < nodeParent.ChildNodes.Count; i++)
            {
                QuestionClass questionClass = new QuestionClass((XmlElement)nodeParent.ChildNodes[i]);
                if(!quectionDic.ContainsKey(i))
                {
                    quectionDic.Add(i, questionClass);
                }
                

                //for (int j = 0; j < nodeParent.ChildNodes[i].ChildNodes.Count; j++)
                //{
                //    Debug.Log(nodeParent.ChildNodes[0].ChildNodes[j].Attributes["text"].Value);
                //}
                //XmlAttributeCollection xmlAttributeCollection = nodeParent.ChildNodes[i].Attributes;
                //Debug.Log(xmlAttributeCollection["title"].Value);
            }
            Debug.Log(quectionDic[3].Title);
          
        }
    }

#header

    public class QuestionClass
    {
         public string Title;
         public string Answer;
         public string OptionA;
         public string OptionB;
         public string OptionC;
         public string OptionD;
        public QuestionClass(XmlElement test)
       {
         Title= test.ChildNodes[0].InnerText  ;
         Answer= test.ChildNodes[1].InnerText;
         OptionA= test.ChildNodes[2].InnerText;
         OptionB= test.ChildNodes[3].InnerText;
         OptionC= test.ChildNodes[4].InnerText;
         OptionD= test.ChildNodes[5].InnerText;
       }
     }
