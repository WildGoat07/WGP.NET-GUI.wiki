    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using SFML;
    using SFML.Window;
    using SFML.System;
    using SFML.Graphics;
    using WGP;

    //We use WGUI because it will have conflicts with the SFML.Window.Window class
    using WGUI = WGP.Gui;

    namespace Example
    {
        class Program
        {
            static WGUI.Window GUIWindow;

            static void Main(string[] args)
            {
                //Always initialize the resources
                WGUI.Init.InitializeResources();

                RenderWindow app = new RenderWindow(new VideoMode(900, 600), "test");

                app.Closed += OnClose;

                /*
                    * Creation of the window.
                    * The first parameter is the render window that will draw the GUI window.
                    * The second parameter are flags to specify the look of the window. By default, it has all the flags activated.
                    * */
                GUIWindow = new WGUI.Window(app, WGUI.Window.Mode.DEFAULT);

                //Set its title (in the case it has a titlebar)
                GUIWindow.Title = "The title !";
            
                //Requestclose is an event triggered when clicking on the cross of the window (require a close button)
                GUIWindow.RequestClose += OnGUIWindowClose;

                //The position of the GUI window
                GUIWindow.Position = new Vector2f(150, 150);

                //Creation of the radiogroup
                WGUI.Radiogroup radiogroup = new WGUI.Radiogroup();

                radiogroup.AddOption("Option 1");
                radiogroup.AddOption("Option 2");

                //Let's link the SelectionChanged event
                radiogroup.SelectionChanged += ChangedState;

                //Finally, we put it in the GUI window
                GUIWindow.Content = radiogroup;

                while (app.IsOpen)
                {
                    app.DispatchEvents();

                    //We have to update it every loop
                    GUIWindow.Update();


                    app.Clear(Color.White);

                    //and we draw it ! (Don't call app.Draw(GUIWindow), it won't compile)
                    GUIWindow.Draw();

                    app.Display();
                }
            }
            static void OnClose(object sender, EventArgs e)
            {
                ((Window)sender).Close();
            }
            static void OnGUIWindowClose(object sender, EventArgs e)
            {
                ((WGUI.Window)sender).Close();
            }
            static void ChangedState(object sender, EventArgs e)
            {
                switch (((WGUI.Radiogroup)sender).Checked)
                {
                    case 0:
                        GUIWindow.Title = "Foo";
                        break;
                    case 1:
                        GUIWindow.Title = "Bar";
                        break;
                }
            }
        }
    }
